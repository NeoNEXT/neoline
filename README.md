# NeoLine Chrome Extension

NeoLine is a thin wallet chrome extension, it provides dapis for developers who want to interact easily with NEO blockchain.

## Install

https://github.com/NeoNextClub/neoline/blob/master/install/en_US.md

## DAPI Reference

https://tutorial.neoline.io/reference/neo3-provider-api

## Environment

Use Node.js `16.20.1` and npm `8.19.4` for local development.

## Development

1. Clone this repository.
2. Run `nvm use` to select the Node.js version in `.nvmrc`.
3. Run `npm ci` to install dependencies from `package-lock.json`.
4. Run `npm run start` for local development.
5. Run `npm run build:chrome` to build release assets for [Chrome extension debugging](https://developer.chrome.com/extensions/tut_debugging).

When changing dependencies, run `npm install` and commit the updated `package-lock.json` with `package.json`.
