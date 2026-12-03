# GitHub Actions CLI (`ghactl`) GitHub Action

<!-- actdocs:start -->
## Description

Installs GitHub Actions CLI (`ghactl`).

## Inputs

| Name | Description | Default | Required |
| :--- | :---------- | :------ | :------: |
| token | GitHub token to use for authentication. | `${{ github.token }}` | yes |
| version | Version of `ghactl` to install; defaults to `latest`. | `latest` | no |

<!-- actdocs:end -->

## Privacy

This Action contacts Chainguard's licensing server to verify authorization. Connection metadata (IP address, GitHub repository identifier, timestamp, and any metadata encoded in the auth token) is transmitted to Chainguard, Inc. even if authorization is denied in accordance with our [Privacy Notice](https://www.chainguard.dev/legal/privacy-notice)
