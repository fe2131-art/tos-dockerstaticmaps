# dockerstaticmaps for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for dockerstaticmaps v0.11.11,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/dietrichmax/docker-staticmaps
Help / documentation: https://github.com/dietrichmax/docker-staticmaps
Source repository: https://github.com/fe2131-art/tos-dockerstaticmaps
Publisher: fe2131-art

## Package contents

The submitted package (`dockerstaticmaps-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `dockerstaticmaps-fe2131art.lang`, `dockerstaticmaps-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-dockerstaticmaps#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0-or-later licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-dockerstaticmaps (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry and performs no update checks. Each time a map is rendered, the server fetches tiles from the public tile provider the user chose (tile.openstreetmap.org, services.arcgisonline.com, server.arcgisonline.com, tile.opentopomap.org, or cartodb-basemaps-a.global.ssl.fastly.net) and sends only tile coordinates; with hillshade enabled it also fetches DEM tiles from AWS Open Data (Terrarium). User-supplied custom tile and marker-image URLs are fetched too, with SSRF protection that blocks private addresses. Without internet access map rendering fails (tiles cannot be fetched).

## Licence

Upstream licence: AGPL-3.0-or-later
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry and performs no update checks. Each time a map is rendered, the server fetches tiles from the public tile provider the user chose (tile.openstreetmap.org, services.arcgisonline.com, server.arcgisonline.com, tile.opentopomap.org, or cartodb-basemaps-a.global.ssl.fastly.net) and sends only tile coordinates; with hillshade enabled it also fetches DEM tiles from AWS Open Data (Terrarium). User-supplied custom tile and marker-image URLs are fetched too, with SSRF protection that blocks private addresses. Without internet access map rendering fails (tiles cannot be fetched).
