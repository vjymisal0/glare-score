# Changelog

## 1.2.0

- Stricter check: `options` that is not an object, such as `analyzeGlare(image, 0.3)`, now rejects with a `TypeError`. Before, it was ignored and the defaults were used. `null` and `undefined` still mean the defaults.
- Fixed a crash with `Set maximum size exceeded` on a hotspot of more than about 16.7 million pixels, as in a very tall image or with a large `downsampleWidth`.
- Large hotspots are measured much faster. A 12 megapixel image at `downsampleWidth: 4000` took 7.5 seconds and now takes 0.3. Scores are unchanged.
- README: removed timings that could not be reproduced, and the claim that white paper is told apart from glare. A white sheet on a darker desk can score 1. `sharp` is a normal dependency and does not need a separate install. `quality` is `good` up to your `threshold`, not a fixed 0.15.
- Set the package homepage to https://glare-score.vijaymisal.tech.

## 1.1.5

- Update sharp to 0.35.6.
- README follows the package standard: default badge style, then License and Support as the last sections.

## 1.1.4

- Set the npm `author` field to Vijay Misal (https://github.com/vjymisal0).

## 1.1.1

- Fixed TypeScript types for CommonJS consumers: `require` now resolves `dist/index.d.cts` instead of the ESM declarations ("masquerading as ESM" under `node16`/`nodenext`).
- Exposed `./package.json` in the exports map.

## 1.1.0

- Upgraded Sharp to 0.35.5.
- Raised the minimum supported Node.js version to 20.9 (Node 18 is end-of-life).
- Upgraded dev tooling (Vitest 5, TypeScript 5.9, tsup 8.5) and resolved all audit advisories.
- CI now tests on Node 22 and 24 and smoke-tests the packed package on Node 20.

## 1.0.3

- Upgraded Sharp to include current security fixes.

## 1.0.2

- Expanded API documentation and documented limitations.

## 1.0.0

- Documented package metadata and release baseline.
