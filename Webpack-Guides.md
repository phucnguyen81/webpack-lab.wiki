# [Webpack Guides](https://webpack.js.org/guides)

## Getting Started
- Have `index.js` that imports `lodash`
- Use webpack to create a bundle that includes both `index.js` and `lodash`
- The `index.hmtl` file can include just the bundle, not `lodash`

## Asset Management
- Import various types of data: css, images, fonts, csv, xml,...

## Output Management
- Generates outputs using multiple entry points
- Cleans output files before each build

## Development
- Source maps where code is originated from
- Watch mode with dev server
- Customize dev server with dev server middlewares

## Code Splitting
- Split the app code into various bundles to be loaded on demand or in parallel
- There are many ways to do code splitting
- Tools for investigating result bundles

## Caching
- Browsers can cache resource files
- Need to cache files not have been changed
- Need to evict files that have been changed

## Environment Variables
- Pass config variables from command line to `webpack.config.js`

## Installation
- Install webpack and webpack-cli with node.js

## Hot Module Replacement (HMR)
- Updates modules at runtime wihtout full refresh
- Used for development, not meant for production
- Supported in many frameworks: React, Vue, Elm, Angular, Svelte


