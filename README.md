# Quietly website

Static public landing page for Quietly, intended for GitHub Pages.

## Publishing

The public `quietly-website` repository owns GitHub Pages. The private application repository
publishes this directory through `.github/workflows/publish-website.yml` when the
`QUIETLY_WEBSITE_PAT` secret is configured. A local fallback is also available:

```bash
./scripts/publish-website.sh
```

The workflow token should be a fine-grained GitHub token restricted to
`chibuikeeugene/quietly-website` with Contents read/write access. The local script uses the
user's existing Git credential helper.

The Mac button opens the repository's GitHub Releases page. The Windows button resolves the
latest `Quietly-Windows-x64-v*.zip` asset from the repository's latest GitHub Release at runtime,
and falls back to the Releases page if no Windows asset is available yet. While the Apple
Developer Program account is not yet upgraded, `vX.Y.Z-dev.N` tags publish clearly labelled
unsigned development ZIPs for macOS and Windows. Normal `vX.Y.Z` tags remain reserved for
Developer ID signing, notarization, and production downloads.

The intended Pages URL is:

```text
https://chibuikeeugene.github.io/quietly-website/
```
