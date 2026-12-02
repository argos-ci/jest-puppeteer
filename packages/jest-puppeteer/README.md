# jest-puppeteer

[![npm version](https://img.shields.io/npm/v/jest-puppeteer.svg)](https://www.npmjs.com/package/jest-puppeteer)
[![npm dm](https://img.shields.io/npm/dm/jest-puppeteer.svg)](https://www.npmjs.com/package/jest-puppeteer)
[![npm dt](https://img.shields.io/npm/dt/jest-puppeteer.svg)](https://www.npmjs.com/package/jest-puppeteer)

Jest preset containing all required configuration for writing integration tests using Puppeteer.

```
npm install jest-puppeteer puppeteer
```

## Usage

```js
// jest.config.js
module.exports = {
  preset: "jest-puppeteer",
};
```

## Connecting to a remote Chrome browser

Use this configuration when Chrome is already running and you have its browser-level CDP WebSocket URL. For example, the [Cloudbrowser connection guide](https://cloudbrowser.tv/docs/connections) shows how to obtain a CDP URL from a hosted Chrome instance.

Supply the full URL as `BROWSER_WS_ENDPOINT` through your shell or CI secret store. When your tests only use the remote browser, you can skip Puppeteer's local browser download by setting `PUPPETEER_SKIP_DOWNLOAD=true` during installation.

```js
// jest.config.js
module.exports = {
  preset: "jest-puppeteer",
  maxWorkers: 1,
};
```

```js
// jest-puppeteer.config.js
const endpoint = process.env.BROWSER_WS_ENDPOINT;
if (!endpoint) {
  throw new Error("Set BROWSER_WS_ENDPOINT to the Chrome CDP WebSocket URL.");
}

module.exports = {
  connect: { browserWSEndpoint: endpoint },
  browserContext: "incognito",
};
```

An explicit `browserWSEndpoint` requires `maxWorkers: 1`. With `browserContext: "incognito"`, each test suite gets a fresh context separate from the remote browser's default profile. The preset closes the test context and disconnects when the suite finishes. The remote Chrome process stays running.
