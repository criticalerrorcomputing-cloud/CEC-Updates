# CEC software updates

Public update metadata for [Critical Error Computing](https://criticalerrorcomputing.com/). Each feed lists the current stable release and an optional newer beta. Installers remain on GitHub Releases.

| Product | Download | Signed JSON |
| --- | --- | --- |
| CEC Drift | [Releases](https://github.com/criticalerrorcomputing-cloud/CEC-Drift/releases/latest) | [drift.json](https://raw.githubusercontent.com/criticalerrorcomputing-cloud/CEC-Updates/main/public/drift.json) |
| CriticalRGB | [Releases](https://github.com/criticalerrorcomputing-cloud/CriticalRGB/releases/latest) | [criticalrgb.json](https://raw.githubusercontent.com/criticalerrorcomputing-cloud/CEC-Updates/main/public/criticalrgb.json) |

Feed signatures cover the product, source repository and publisher IDs, release channels, installer names, sizes, SHA-256 hashes and validity period. A signed feed does not imply a Windows code signature on the installer. Clients supporting this format must verify the signature with their bundled public key before using any release details.

The public folder is a static deployment. No installer, credential or private signing key is hosted here.
