# Quietly website

Static public landing page for Quietly, intended for GitHub Pages.

## Publishing

The website is deployed from the `website/` directory in the main repository through
`.github/workflows/pages.yml`.

The download buttons point to the main repository's GitHub Releases page. While the Apple
Developer Program account is not yet upgraded, `vX.Y.Z-dev.N` tags publish clearly labelled
unsigned development ZIPs for macOS and Windows. Normal `vX.Y.Z` tags remain reserved for
Developer ID signing, notarization, and production downloads.

The intended Pages URL is:

```text
https://chibuikeeugene.github.io/quietly-website/
```
