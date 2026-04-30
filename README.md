# firetail-deploy-chrome-extension

A GitHub Action to publish a Chrome extension to the Chrome Web Store.

> **Note:** This is a fork of [browser-actions/release-chrome-extension](https://github.com/browser-actions/release-chrome-extension).

## Usage

Add the following step to your GitHub Actions workflow to deploy your Chrome extension:

```yaml
- name: Deploy Chrome Extension
  uses: FireTail-io/firetail-deploy-chrome-extension@main
  with:
    extension-id: ${{ secrets.CHROME_EXTENSION_ID }}
    extension-path: "path/to/your/extension.zip"
    oauth-client-id: ${{ secrets.CHROME_OAUTH_CLIENT_ID }}
    oauth-client-secret: ${{ secrets.CHROME_OAUTH_CLIENT_SECRET }}
    oauth-refresh-token: ${{ secrets.CHROME_OAUTH_REFRESH_TOKEN }}
```

### Full workflow example

```yaml
name: Deploy Chrome Extension

on:
  push:
    tags:
      - 'v*'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Build extension
        run: |
          # Your build steps here
          # Ensure the output is a .zip file

      - name: Deploy to Chrome Web Store
        uses: FireTail-io/firetail-deploy-chrome-extension@main
        with:
          extension-id: ${{ secrets.CHROME_EXTENSION_ID }}
          extension-path: "dist/extension.zip"
          oauth-client-id: ${{ secrets.CHROME_OAUTH_CLIENT_ID }}
          oauth-client-secret: ${{ secrets.CHROME_OAUTH_CLIENT_SECRET }}
          oauth-refresh-token: ${{ secrets.CHROME_OAUTH_REFRESH_TOKEN }}
```

### Inputs

| Name                  | Description                                      | Required |
| --------------------- | ------------------------------------------------ | -------- |
| `extension-id`        | The ID of the Chrome extension to publish.       | Yes      |
| `extension-path`      | The path to the extension `.zip` file to upload. | Yes      |
| `oauth-client-id`     | The OAuth2 client ID for Chrome Web Store API.   | Yes      |
| `oauth-client-secret` | The OAuth2 client secret for Chrome Web Store API. | Yes    |
| `oauth-refresh-token` | The OAuth2 refresh token for Chrome Web Store API. | Yes    |

### Authentication

The `oauth-client-id`, `oauth-client-secret`, and `oauth-refresh-token` are required to authenticate with the Chrome Web Store API. See the [Chrome Web Store API documentation](https://developer.chrome.com/docs/webstore/using-api) for details on obtaining these credentials.

A mock OAuth2 application is included for development/testing to obtain a refresh token:

```console
$ node oauth-mock-app/server.mjs
```

## License

[MIT](LICENSE)
