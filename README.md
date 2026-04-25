# arqo-releases

Public download artifacts for the **Arqo desktop app** (macOS, Windows).

The Arqo source repo ([ahujatries/Arqo1](https://github.com/ahujatries/Arqo1))
is private. This repo only carries built binaries — `.dmg`, `.msi`,
`.app.tar.gz`, NSIS `.exe` — so install scripts and direct download
links work without GitHub authentication.

## Install

### macOS (Apple Silicon)

```
curl -fsSL https://tryarqo.com/install-mac.sh | bash
```

### Windows (x86_64)

Grab the `.msi` from the [latest release](../../releases/latest),
run it, and click **More info → Run anyway** past the SmartScreen
warning (in place until the EV cert lands).

## Releases

Every public beta is tagged here: see the
[Releases tab](../../releases).

## Why a separate repo?

- **Source stays private** — closed PRs, design discussions, ticket
  history, and unreleased work don't leak.
- **Binaries are public** — `curl | bash` and the `tryarqo.com/download`
  page work without auth. GitHub's CDN serves them as fast as any
  third-party object store, with no extra vendor accounts.
- **Trivially portable** — if we move to Cloudflare R2 or S3 later,
  the only change is the URL constant in `public/install-mac.sh`.

## License

Released binaries are © Arqo, Inc., free during beta. See the
[main repo](https://github.com/ahujatries/Arqo1) for license terms
on the underlying source (closed-source until further notice;
specific open-source carve-outs like `@arqo/fdx` are on the JMNPR
roadmap).
