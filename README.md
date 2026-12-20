# docflow-signing

Operator-side keypair + signing bundle for the [Docflow](https://github.com/ochahboune/docflow)
product. Ed25519 licence keys + Ed25519 per-module keys + the signed
`.dfmod` modules that the Docflow engine loads at runtime.

> ⚠️ **Archived / portfolio.** Companion repo to Docflow, preserved for
> reference only. No active development.

## What it holds

- Operator-side Ed25519 signing keys (public halves only — private keys
  are **never** committed; they live in an offline key safe).
- Issued `.dfmod` module bundles (signed payloads consumed by the engine).
- `.sig` files pairing each shipped artefact with its detached signature.

## Not in this repo

- Private keys. See `docs/licence-keys.md` in the main Docflow repo for
  the offline key custody runbook.
- The licence CLI itself. That lives at
  [`docflow/docflow-licence-cli`](https://github.com/ochahboune/docflow/tree/main/docflow-licence-cli).
