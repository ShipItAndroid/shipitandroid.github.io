# shipitandroid.github.io

Serves `/.well-known/assetlinks.json` for the public Ship It Android demo apps:

- `dev.shipit.applinksverification.*` (App Links verification video): the fixed flavor's fingerprint matches its signing key; the broken flavor lists a different fingerprint on purpose, so verification fails.
- `dev.shipit.passkeysassetlinks.fixed` (passkeys video): the broken flavor is deliberately not listed, so Credential Manager cannot associate it with the domain.

The fingerprint is the demo debug signing key. Nothing else is hosted here.
