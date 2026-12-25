# Quietly website

Static public landing page for Quietly, intended for GitHub Pages.

## Publishing

The website should live in a separate public repository, for example `chibuikeeugene/quietly-website`. Keep the application source repository private.

The download buttons currently point to the public `quietly-downloads` release repository. Do not publish an unsigned development build as the main public download. The release pipeline should first sign the app with Developer ID, notarize it, staple the ticket, and publish the resulting DMG/ZIP and checksum.
