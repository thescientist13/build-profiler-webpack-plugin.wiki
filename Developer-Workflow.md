# Developer Workflow

## Overview
This guide details how to get started working on this package.

## Setup
1. Clone the repo
1. Install dependencies by running `npm install`

## Tools Used
- [Ava](https://github.com/avajs/ava) - Testing Framework
- [Babel](https://babeljs.io/) - Transpiler for converting ES6 source code into consumable ES5
- [ESLint](http://eslint.org/) - Lints the package using rules from [Keystone's](https://github.com/kenzanlabs/keystone) [ValidateJS](https://github.com/kenzanlabs/pipeline-validate-js) pipeline

## Tasks
### Local Development
`npm run develop` - runs tests and watches for file changes

### Building
`npm run build` - builds the application (`lint`, `test` and `transpile` tasks) and generates "dist" (consumer) output

### Testing
`npm run test` - runs tests and generates coverage