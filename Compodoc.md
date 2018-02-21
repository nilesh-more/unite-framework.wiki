## What is Compodoc?

Compodoc is a documentation tool for Angular applications. It generates a static documentation of your application.

## Why Use Compodoc?

Compodoc helps Angular developers providing a clear and helpful documentation of their application.

Others developers of your team, or internet visitors for a public documentation, can easily understand the features of your application or library.

## Installation

**Node.js versions**
 - Compodoc is tested with only LTS versions : v8.9.1, v6.12.0 & v4.8.6

**Angular-CLI**
 - Compodoc supports last Angular-CLI version: 1.5
 - Just run Compodoc in a fresh or existing project.

## Global installation
**Install from npm:**
  - `npm install -g @compodoc/compodoc`

**If you use PowerShell on Windows, add quotes:**
  - `npm install -g "@compodoc/compodoc"`

## Local installation
  - `npm install --save-dev @compodoc/compodoc`
  - Define a script task for it in your package.json:
    - `"scripts":{
       "compodoc": "./node_modules/.bin/compodoc -p tsconfig.json"
      }`
  - and run it like a normal npm script:
    - `npm run compodoc`

## Render documentation and serve it with compodoc

- Documentation is generated in default output folder, and a local HTTP server is available at http://localhost:8080
   - `compodoc -p src/tsconfig.json -s`