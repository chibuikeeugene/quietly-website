# Quietly website

Static public landing page for Quietly, intended for GitHub Pages.

## Publishing

The website is deployed from the `website/` directory in the main repository through
`.github/workflows/pages.yml`.

The download buttons point to the main repository's latest GitHub Release. Do not publish an
unsigned development build as the main public download. The release pipeline should first
sign the macOS app with Developer ID, notarize it, staple the ticket, and publish the macOS
DMG/ZIP plus the Windows ZIP and checksums.

The intended Pages URL is:

```text
https://chibuikeeugene.github.io/quietly-website/
```
