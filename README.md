# wasteland-plugin-ukrainian

Інтерфейс [Wasteland Next](https://github.com/alexbeatnik/WastelandNext) українською.

The app's interface in Ukrainian. A dictionary and nothing else — no `main`, so no code, so nothing to approve.
Installing it is as consequential as changing a setting.

## What is in it

[`plugins/ukrainian/locales/uk.json`](plugins/ukrainian/locales/uk.json), a flat map from the app's own string keys to
Ukrainian. A key the pack does not have falls back to English rather than showing the key — a half-translated screen is
readable, a screen of identifiers is not.

The register is the app's: the interface talks in short imperatives on buttons, and this follows that rather than
translating the words one at a time.

## Publishing

**A push to `main` publishes.** [The workflow](.github/workflows/release.yml) runs the tests, packs
`plugins/ukrainian/` into `ukrainian-<version>.zip`, uploads it to the rolling release tagged `plugins`, commits a
regenerated [`index.json`](index.json) naming the archive and its SHA-256, and takes the superseded archives off.

The app reads that index from `main` and refuses to install anything whose bytes do not match the published checksum.
To release, bump `version` in [`plugins/ukrainian/plugin.json`](plugins/ukrainian/plugin.json) and push.

## Locally

```sh
npm test
npm run index -- --base-url=https://github.com/alexbeatnik/wasteland-plugin-ukrainian/releases/download/plugins
```

The tests parse the locale file. A pack that ships invalid JSON installs and then leaves the interface in English with
no reason given anywhere the user can see.

## Licence

Apache 2.0, same as the app.
