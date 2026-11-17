# GitHub Actions CLI (`ghactl`) GitHub Action

## Description

<!-- AUTO-DOC-DESCRIPTION:START - Do not remove or modify this section -->

Installs GitHub Actions CLI (`ghactl`).

<!-- AUTO-DOC-DESCRIPTION:END -->

## Inputs

<!-- AUTO-DOC-INPUT:START - Do not remove or modify this section -->

|  INPUT  |  TYPE  | REQUIRED |         DEFAULT         |                      DESCRIPTION                      |
|---------|--------|----------|-------------------------|-------------------------------------------------------|
|  token  | string |   true   | `"${{ github.token }}"` |        GitHub token to use for authentication.        |
| version | string |  false   |       `"latest"`        | Version of `ghactl` to install; defaults to `latest`. |

<!-- AUTO-DOC-INPUT:END -->

## Outputs

<!-- AUTO-DOC-OUTPUT:START - Do not remove or modify this section -->
No outputs.
<!-- AUTO-DOC-OUTPUT:END -->

## Privacy

This Action contacts Chainguard's licensing server to verify authorization. Connection metadata (IP address, GitHub repository identifier, timestamp, and any metadata encoded in the auth token) is transmitted to Chainguard, Inc. even if authorization is denied in accordance with our [Privacy Notice](https://www.chainguard.dev/legal/privacy-notice)
