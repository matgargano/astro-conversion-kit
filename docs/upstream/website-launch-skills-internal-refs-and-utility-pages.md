# Upstream: `output.internal-refs` and `output.noindex-utility-pages` false positives

For [website-launch-skills](https://github.com/ethanplusai/website-launch-skills), file `skills/pre-launch/scripts/lib/output.mjs`.
The kit vendors that skill and must not edit it here (see AGENTS.md), so the change is written down for upstream. The kit
carries a stop-gap in `skills/convert-site/scripts/prelaunch-reconcile.mjs` until it lands.

Found on a1applianceshop.com (WordPress to static), vendored commit `0fbb707`.

## 1. `output.internal-refs`: a path a `_redirects` rule serves is not broken

Every page of that site links to `/review`. The build's `_redirects` holds
`/review https://g.page/r/CXZs7nArspb1EAg/review 301`, and live redirects it the same way. `resolveInBuild` looks only for
files, so the check reports the link as a 404 on every page (134 rows).

Fix: a reference also resolves when a rule in the build's `_redirects` serves its path. Rules read: `from  to  [status]`,
`#` comments, `301!` forced; a splat (`/old/*`) or `:name` placeholder matches; a 4xx rule serves nothing; a rule matching a
query string is skipped. A splat rule needs something after the slash, so `/old/*` does not serve `/old`.

## 2. `output.noindex-utility-pages`: match whole slug words, in a short slug

`UTILITY_PATH = /thank|thanks|confirm|success|demo|preview|test/i` matches substrings, so
`/latest-trends-in-laundry-room-design-and-efficient-appliances-2025/` is flagged (`latest` contains `test`). Live serves both
pages as `index, follow`.

Whole words alone are not enough. `/customer-success-stories-real-life-repairs-from-staten-island-homes/` contains the whole
word `success`, so it would still be flagged. The proposal also requires the slug (a path segment) to be at most three words:
an article whose title contains a utility word is an article, and `/thank-you/`, `/order-confirmation/`, `/demo/` and
`/test-page/` are still caught. The cost: a short slug like `/customer-success/` is still flagged. Raise or drop
`MAX_UTILITY_SLUG_WORDS` if that is wrong for upstream.

`confirmed`, `confirmation` and `successful` are listed because the substring match used to catch them.

## Diff

Against `0fbb707`. Checked on a scratch copy with a fabricated build: `/review` (301 rule) no longer reported, `/gone` (404
rule) and `/missing` still are; `/thank-you`, `/demo`, `/order-confirmation` still flagged; the `customer-success-stories-...` and
`latest-trends-...` pages are not.

```diff
--- a/skills/pre-launch/scripts/lib/output.mjs
+++ b/skills/pre-launch/scripts/lib/output.mjs
@@ -179,6 +179,29 @@
   },
 })
 
+// The rules of the build's `_redirects` (`from  to  [status]`, `#` comments, `301!` forced) that answer with a redirect or a
+// rewrite. A 4xx rule serves nothing, and a rule that matches on a query string is not read.
+function redirectRules(ctx) {
+  const rules = []
+  for (const line of (textOf(ctx, '_redirects') ?? '').split(/\r\n|\r|\n/)) {
+    const trimmed = line.trim()
+    if (trimmed === '' || trimmed.startsWith('#')) continue
+    const [from, to, status] = trimmed.split(/\s+/)
+    const code = String(status ?? '301').replace(/!$/, '')
+    if (!from?.startsWith('/') || !to || from.includes('?') || !/^[23]\d\d$/.test(code)) continue
+    const source = from === '/' ? '/' : from.replace(/\/+$/, '')
+    const pattern = source.split('/').map((seg) => seg.replace(/[.+?^${}()|[\]\\]/g, '\\$&').replace(/\*/g, '.*').replace(/^:[A-Za-z_]\w*$/, '[^/]+')).join('/')
+    rules.push(new RegExp(`^${pattern}$`))
+  }
+  return rules
+}
+
+// A path a `_redirects` rule serves resolves as surely as a file does: `/review` redirected to a review page is not a 404.
+const redirectServes = (ctx, path) => {
+  const clean = normalizePath(path)
+  return redirectRules(ctx).some((re) => re.test(clean))
+}
+
 const internalRefs = check({
   id: 'output.internal-refs',
   title: 'An internal reference resolves to no file',
@@ -195,7 +218,7 @@
       for (const reference of rawReferences(body)) {
         const path = referencePath(ctx, reference, rel)
         if (path === null) continue
-        if (resolveInBuild(ctx, path) !== null) continue
+        if (resolveInBuild(ctx, path) !== null || redirectServes(ctx, path)) continue
         const key = `${rel} -> ${path}`
         if (seen.has(key)) continue
         seen.add(key)
@@ -489,7 +512,15 @@
   },
 })
 
-const UTILITY_PATH = /thank|thanks|confirm|success|demo|preview|test/i
+// A utility page is named for its job: /thank-you/, /order-confirmation/, /demo/, /test-page/. The words count only as whole
+// hyphen-separated words (`latest` and `contest` are not `test`) and only in a short slug, so an article whose title merely
+// contains one (/customer-success-stories-real-life-repairs-from-staten-island-homes/) is not taken for one.
+const UTILITY_WORD = /^(?:thank|thanks|confirm|confirmed|confirmation|success|successful|demo|preview|test)$/i
+const MAX_UTILITY_SLUG_WORDS = 3
+const isUtilityPath = (path) => String(path).split('/').some((segment) => {
+  const words = segment.split(/[^a-z0-9]+/i).filter(Boolean)
+  return words.length <= MAX_UTILITY_SLUG_WORDS && words.some((word) => UTILITY_WORD.test(word))
+})
 
 const noindexUtility = check({
   id: 'output.noindex-utility-pages',
@@ -498,7 +529,7 @@
   run(ctx) {
     requireBuild(ctx)
     const indexable = pages(ctx)
-      .filter((page) => UTILITY_PATH.test(page.path))
+      .filter((page) => isUtilityPath(page.path))
       .filter((page) => !isNoindex(page.page))
       .map((page) => `${page.rel} (${page.path}) has no noindex`)
     if (indexable.length === 0) return []
```

## Tests to add upstream

- `internal-refs`: a build with `_redirects` `/review https://example.com/r 301` and a page linking `/review` reports nothing; a page
  linking `/gone` (`/gone /x 404`) or `/old` (`/old/* /new/:splat 301`) still reports.
- `noindex-utility-pages`: `/thank-you`, `/demo`, `/order-confirmation` are reported without noindex; `/latest-trends-in-laundry-room`
  and a long slug containing `success` are not.
