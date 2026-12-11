# recipya for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for recipya 1.2.2,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/reaper47/recipya
Help / documentation: https://github.com/reaper47/recipya
Publisher: fe2131-art

## Package contents

The submitted package (`recipya-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `recipya-fe2131art.lang`, `recipya-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: on first start Recipya downloads the FDC nutrition database (about 65 MB) from GitHub (media.githubusercontent.com) and needs internet for that, and checks GitHub for updates every three days. Importing a recipe from the web fetches the URL the user specifies; Mealie, Tandoor and Nextcloud Cookbook imports connect only to the server the user specifies. Registration and password reset attempt a SendGrid API call even when no SendGrid key is configured; email is sent via SendGrid only if the administrator configures it. Azure AI Document Intelligence OCR is used only if the administrator configures its endpoint and key, sending recipe images or PDFs to Azure. No analytics or telemetry.

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: on first start Recipya downloads the FDC nutrition database (about 65 MB) from GitHub (media.githubusercontent.com) and needs internet for that, and checks GitHub for updates every three days. Importing a recipe from the web fetches the URL the user specifies; Mealie, Tandoor and Nextcloud Cookbook imports connect only to the server the user specifies. Registration and password reset attempt a SendGrid API call even when no SendGrid key is configured; email is sent via SendGrid only if the administrator configures it. Azure AI Document Intelligence OCR is used only if the administrator configures its endpoint and key, sending recipe images or PDFs to Azure. No analytics or telemetry.
