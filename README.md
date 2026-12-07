# @balmli/homey-moment-timezone

[Moment Timezone](https://momentjs.com/timezone/) 0.6.6 with the full time zone data (IANA 2026f), packaged for Homey apps on top of [@balmli/homey-moment](https://github.com/balmli/node-homey-moment) (Moment.js 2.31.0). TypeScript declarations are included.

## Install

The package is published on the public npm registry, so no token is needed:

```bash
npm install @balmli/homey-moment-timezone
```

```js
const moment = require('@balmli/homey-moment-timezone');

moment.tz('2026-12-07 12:00', 'Europe/Oslo').format();
```

Requires Node.js 24 or later.

## Updating Moment Timezone

Copy `builds/moment-timezone-with-data.js` and `index.d.ts` from the `moment-timezone` npm package, and replace `require('moment')` with `require('@balmli/homey-moment')` in both. In `index.d.ts`, also change `declare module 'moment'` to `declare module '@balmli/homey-moment'`. Then run `npm test`.

## Publishing

Publishing a GitHub release runs the `Publish to npm` workflow, which publishes to npmjs.org with npm trusted publishing. Bump `version` in `package.json` first. `@balmli/homey-moment` must already be on npmjs.org.

## License

ISC. Moment Timezone is MIT licensed, see [LICENSE-moment-timezone](LICENSE-moment-timezone).
