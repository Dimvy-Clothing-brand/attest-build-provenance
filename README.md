)[![Continuous Integration](https://github.com/Dimvy-Clothing-brand/attest-build-provenance/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Dimvy-Clothing-brand/attest-build-provenance/actions/workflows/ci.yml)

# Attest Build Provenance GitHub Action

Generate signed build provenance attestations for workflow artifacts, powered by the [`@actions/attest`](https://github.com/actions/attest) package.

## Overview

This GitHub Action enables you to create and sign [SLSA build provenance](https://slsa.dev/spec/v0.2/provenance/v0.2) attestations for your workflow artifacts using the [in-toto](https://in-toto.io/) format. Attestations cryptographically bind a subject (artifact and its digest) to a provenance predicate, signed with a short-lived certificate from [Sigstore](https://www.sigstore.dev/).

- **Public repositories:** Use the public-good Sigstore instance.
- **Private/internal repositories:** Use the GitHub private Sigstore instance (requires GitHub Enterprise Cloud).

Provenance attestations are uploaded to the GitHub Attestations API and linked to the initiating repository.

## Features

- **Automated provenance:** Binds artifact digests to build metadata.
- **Sigstore signing:** Uses OIDC-based, short-lived certificates.
- **Flexible subjects:** Supports path, digest, or checksum file input.
- **Easy integration:** Simple YAML configuration for GitHub Actions workflows.

## Usage

1. **Set permissions** in your workflow:
   ```yaml
   permissions:
     id-token: write
     attestations: write
   ```

2. **Add the Action after your artifact build step:**
   ```yaml
   - uses: actions/attest-build-provenance@v2
     with:
       subject-path: '<PATH TO ARTIFACT>'
   ```

   - `subject-path`: Path or pattern for the artifact(s) to attest.
   - Alternatively, use `subject-digest` or `subject-checksums`.

3. **Inputs**
   - See [`action.yml`](./action.yml) for all supported inputs:
     - `subject-path`, `subject-digest`, `subject-name`, `subject-checksums`
     - `push-to-registry`, `show-summary`, `github-token`

4. **Outputs**
   - `bundle-path`: Path to the attestation bundle file.
   - `attestation-id`: ID of the attestation.
   - `attestation-url`: URL for the attestation summary.

## Example Workflow

```yaml
name: Build and Attest
on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      attestations: write
    steps:
      - uses: actions/checkout@v4
      - name: Build artifact
        run: make build
      - uses: actions/attest-build-provenance@v2
        with:
          subject-path: dist/my-artifact.tar.gz
```

## Requirements

- Node.js 20.x
- GitHub Actions runner
- Proper workflow permissions

## Development

- Source code: [`src/`](./src/)
- Main entrypoint: [`src/index.ts`](./src/index.ts)
- Test with: `npm test`
- Lint: `npm run lint`
- Build: `npm run package`

## Release Process

See [`RELEASE.md`](./RELEASE.md) for tagging and publishing instructions.

## License

MIT License

---

> For more details, see the [GitHub Attestation documentation](https://docs.github.com/en/actions/security-guides/using-artifact-attestations-to-establish-provenance-for-builds) and [SLSA provenance](https://slsa.dev/spec/v0.2/provenance/v0.2).
