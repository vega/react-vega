# Changelog

For earlier releases, see the [GitHub releases](https://github.com/vega/react-vega/releases).

## [8.1.0](https://github.com/vega/react-vega/compare/v8.0.0...v8.1.0) (2026-12-26)

### Features

- Support `vega-embed` v8 while keeping v7 compatibility ([#737](https://github.com/vega/react-vega/pull/737)). See the [upgrade notes](README.md#using-vega-embed-v8) for changes in upstream embed options and cleanup behavior.

### Fixes

- Declare the BSD-3-Clause license in the package metadata ([#622](https://github.com/vega/react-vega/issues/622)).
- Limit the npm package to built output, the changelog, license, and README. Exclude local settings, tests, stories, and development configuration.
- Add an explicit TypeScript declaration entry to the package exports.

### Maintenance

- Update development dependencies and CI, and use ES2022 for TypeScript compilation.
- Run lint and headless browser tests before releasing.
