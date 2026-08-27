# MakeFaster render-performance research — Payload admin panel

An autonomous [makefaster](https://makefaster.dev) loop was run against this fork's admin
dashboard (`/admin`, `test/_community` config, production `next build` + `next start`,
in-memory MongoDB). North star: cold Lighthouse LCP, median of 5–7 runs per condition,
dedicated headless Chrome with isolated profiles.

## Outcome

**No change was kept.** Every measured experiment either regressed cold LCP or fell inside
the measurement noise floor, so the branch intentionally ships no source changes — this
report documents the findings instead.

|                            | cold LCP | cold FCP | cold TBT | warm LCP |
| -------------------------- | -------- | -------- | -------- | -------- |
| baseline (pooled, 19 runs) | 3482 ms  | 1818 ms  | 203 ms   | 64 ms    |
| final (identical code)     | 3482 ms  | 1818 ms  | 203 ms   | 64 ms    |

**Observed (unsimulated) LCP equals FCP at ~135 ms** — the dashboard, including the LCP
element (a widget's empty-state text), is fully server-rendered and paints with first
paint. The 3.3–5.6 s "LCP" is Lighthouse's lantern simulation, whose pessimistic estimate
for text LCP includes the entire boot JavaScript graph (~810 KB gzip across 14 chunks).
The simulated metric is bimodal (~3.3 s and ~5.2 s modes), producing a ~2.2 s noise floor.

## Experiments (8 measured, all reverted)

1. **Lazy-load optional UI libraries** (react-select, react-datepicker, monaco, react-image-crop)
   — boot JS dropped 810→712 KB gzip, but Turbopack re-partitioned render-blocking CSS from
   23 to 35 files; FCP +164 ms, cold LCP +924 ms.
2. **Cut critical-path JS via a dynamic-import import map** (top-level-await imports in the
   generated `importMap.js`) — Turbopack still placed the lexical editor's client bundle in
   the initial chunk group; +290 ms.
3. **Drop the mono-font preload** (33 KB woff2 never painted on the entry view) — −81 ms
   over 12 runs, far below the noise floor.
4. **Inline all render-blocking CSS** (`experimental.inlineCss`) — FCP −239 ms, but the
   137 KB-gzip document delayed async script start and cold LCP regressed +1391 ms.
5. **Merge small chunks** (`experimental.turbopackChunking` knobs) — initial requests only
   fell 14→12 JS; CSS unaffected by every knob; within noise.
6. **Flatten the shared stylesheet `@import` chain** — byte-identical output; Turbopack had
   already collapsed the chain. No-op.
7. **Partial prerendering** (`cacheComponents`, product-supported flag) — server TTFB fell
   to ~4 ms, but simulated LCP was unchanged (JS-graph-bound) and streaming introduced
   CLS 0.56 in one run.
8. **Lazy boundaries with stylesheets hoisted eager** — JS again −100 KB, but Turbopack
   fragments render-blocking CSS on _any_ async boundary regardless of where styles are
   imported; FCP +165 ms, LCP +598 ms.

## Load-bearing findings

- The admin client bundle is one Turbopack chunk group shared by every route: the
  `exports/client/index.ts` barrel is the client boundary, and the generated import map
  statically reaches the whole lexical client bundle from the root layout. Client-reference
  _reachability_, not render-time usage, decides what ships — so the dashboard downloads
  the rich text editor, datepicker, and select even though it renders none of them.
- On this Next.js 16/Turbopack stack, any attempt to split that group (React.lazy,
  dynamic imports, chunking knobs) re-partitions render-blocking CSS into more requests,
  which costs more in simulated RTT than the JS bytes save. Real bundle-size wins need
  either Turbopack-level CSS chunk merging or a finer-grained client-boundary architecture
  (per-component client entry points instead of one barrel).
- Everything else is already right: runtime gzip, content-hashed immutable assets, ETags,
  self-hosted preloaded fonts, on-demand locale data, client-key-filtered translations,
  async scripts, server-side redirects, and a fully server-rendered entry view.
