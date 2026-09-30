# Publish to Fulgeon

Publish a version of your app on [Fulgeon](https://fulgeon.com/apps) straight from your CI: this action creates the version, uploads your artifacts, and publishes it. It is a thin wrapper around [`@fulgeon/cli`](https://www.npmjs.com/package/@fulgeon/cli).

## Usage

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: 20

- uses: JaviHG/fulgeon-publish-action@v1
  with:
    token: ${{ secrets.FULGEON_TOKEN }}   # your API key, flg_…
    app: myapp
    version: 1.2.0
    changelog: "@CHANGELOG.md"
    files: |
      dist/*.dmg
      dist/*.exe
      dist/*.AppImage
```

Targets (macOS, Windows, Linux, arm64…) are guessed from the file names; pass `targets:` to override. Add `dry-run: "true"` to see what would happen without touching anything, or `draft: "true"` to upload everything and review it in your dashboard before publishing.

Get your API key from your Fulgeon dashboard, under **API keys**, and store it as a repository secret. The key is shown once and only its hash is kept server side.

## Inputs and outputs

See [`action.yml`](action.yml): every input is documented there, including `channel` (stable/beta/alpha), `api` for self-hosted testing, and `cli-version` to pin the CLI. Outputs: `url` (public page of the app) and `version-id`.

## License

MIT. The CLI it installs is also MIT.
