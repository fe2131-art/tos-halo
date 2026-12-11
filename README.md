# halo for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for halo 2.27.4,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/halo-dev/halo
Help / documentation: https://github.com/halo-dev/halo
Publisher: fe2131-art

## Package contents

The submitted package (`halo-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `halo-fe2131art.lang`, `halo-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: a basic site needs nothing sent off the NAS and no analytics or telemetry was found in the GPL-3.0 community edition (the Professional and Store commercial editions are a separate product and image and are not included). Only when an administrator uses them does Halo contact the Halo app store at halo.run (theme/plugin browsing and installation, including the preset app-store-integration plugin), download a theme/plugin from a URL the administrator enters, fetch hyperlink-card metadata for URLs inserted in content, or contact services the administrator configures (SMTP mail, external attachment storage, OAuth login providers, AI providers for the preset AI plugins, and any service an installed theme or plugin uses). Embedded H2 database in the app data folder, no external database; upstream does not recommend H2 for production use, so back the folder up. No fixed default administrator: the /system/setup wizard creates the super administrator on first start, complete it immediately; user registration is closed by default. Plain HTTP, trusted LAN only or your own HTTPS reverse proxy, never expose the plain port to the internet. Root-start exemption: the official image has no USER, runs as root and writes its work directory /root/.halo2 (under /root, mode 700) as root, with no upstream chown or privilege-drop step, so Halo itself runs as root inside the container and the container must start as root

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: a basic site needs nothing sent off the NAS and no analytics or telemetry was found in the GPL-3.0 community edition (the Professional and Store commercial editions are a separate product and image and are not included). Only when an administrator uses them does Halo contact the Halo app store at halo.run (theme/plugin browsing and installation, including the preset app-store-integration plugin), download a theme/plugin from a URL the administrator enters, fetch hyperlink-card metadata for URLs inserted in content, or contact services the administrator configures (SMTP mail, external attachment storage, OAuth login providers, AI providers for the preset AI plugins, and any service an installed theme or plugin uses). Embedded H2 database in the app data folder, no external database; upstream does not recommend H2 for production use, so back the folder up. No fixed default administrator: the /system/setup wizard creates the super administrator on first start, complete it immediately; user registration is closed by default. Plain HTTP, trusted LAN only or your own HTTPS reverse proxy, never expose the plain port to the internet.
