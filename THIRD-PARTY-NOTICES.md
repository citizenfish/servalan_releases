# Third-party notices

Servalan is built with the open-source software and open data below. Each
installer carries this file, with the full licence texts in a `licences`
folder beside it. In Servalan, choose About Servalan, then Licences…, to
open them.

Servalan itself is under the MIT licence.

## Software

| Component | Version | Licence | Full text in the app's `licences` folder |
| --- | --- | --- | --- |
| Qt, including Qt WebEngine | 6.11.2 | LGPL-3.0. Used unmodified, as separate shared libraries | `Qt-PySide6.txt`, `LGPL-3.0.txt`, `GPL-3.0.txt` |
| Qt for Python (PySide6, Shiboken6) | 6.11.2 | LGPL-3.0, as Qt | `Qt-PySide6.txt` |
| Chromium, inside Qt WebEngine | as in Qt WebEngine 6.11.2 | BSD-3-Clause, and its third-party components' licences, the most restrictive LGPL-2.1 | `Chromium-LICENSE.txt`, `QtWebEngine-third-party.txt`, `LGPL-2.1.txt` |
| MapLibre GL JS | 6.11.2 | BSD-3-Clause | `MapLibre-GL-JS-LICENSE.txt` |
| Terra Draw | 1.35.0 | MIT | `Terra-Draw-LICENSE.txt` |
| Terra Draw MapLibre GL adapter | 1.4.1 | MIT | `Terra-Draw-MapLibre-adapter-LICENSE.txt` |
| Lucide, the toolbar's icons (`lucide-static`) | 1.77.0 | ISC; the icons derived from Feather, `download` and `search` among them, MIT | lucide-static's `LICENSE`, whole, beside the icons: `assets/icons/toolbar/LICENSE` |
| OS API branding (the OS Maps API logo) | 0.4.0 | Open Government Licence v3.0 | `OS-API-branding-README.md` |
| pyproj | 3.8.0 | MIT | `python-packages/pyproj/LICENSE` |
| PROJ, inside pyproj | 9.8.1 | MIT | `python-packages/pyproj/LICENSE_proj` |
| libtiff, libjpeg-turbo, libwebp, zstd, XZ Utils, zlib, curl, SQLite, inside pyproj (which ones depends on the OS) | as in pyproj 3.8.0 | libtiff, IJG and BSD-3-Clause, BSD-3-Clause, BSD-3-Clause, 0BSD, zlib, curl; SQLite is public domain | `pyproj-native-libraries.txt` |
| NumPy | 2.5.3 | BSD-3-Clause, with the licences of the code it bundles | `python-packages/numpy/` |
| GeographicLib | 2.1 | MIT | `python-packages/geographiclib/LICENSE` |
| keyring | 25.7.0 | MIT | `python-packages/keyring/LICENSE` |
| jaraco.classes, jaraco.context, jaraco.functools, more-itertools (used by keyring) | 3.4.0, 6.1.2, 4.6.0, 11.1.0 | MIT | `python-packages/` |
| certifi (used by pyproj) | 2026.7.22 | MPL-2.0 | `python-packages/certifi/LICENSE` |
| packaging, setuptools (collected by the app builder) | 26.3, 84.0.0 | Apache-2.0 or BSD-2-Clause; MIT | `python-packages/` |
| fitdecode (when FIT files can be opened) | 0.11.0 | MIT | `python-packages/fitdecode/LICENSE.txt` |
| Python | 3.12 | PSF License, and the licences of the software it incorporates (OpenSSL: Apache-2.0) | `Python-3.12.txt` |
| BRouter, the routing engine (its routing-only jar, `brouter.jar`) | 1.7.10 | MIT | `BRouter-LICENSE.txt` |
| Eclipse Temurin, the Java runtime BRouter runs on, trimmed to the `java.base` module | 21.0.12.1+1 | GPL-2.0 with the Classpath Exception | `Temurin-21-LICENSE.txt`, `Temurin-21-ASSEMBLY_EXCEPTION.txt`, `Temurin-21-ADDITIONAL_LICENSE_INFO.txt`, `Temurin-21-NOTICE.txt` |

The `python-packages` folder is copied from each package as installed for
the build, so it always matches what that installer carries.

## Icons

- **Lucide:** the main toolbar's icons are Lucide 1.77.0 (https://lucide.dev),
  eight of its SVG files from the `lucide-static` package, unmodified (each
  keeps its `@license` comment), in the app's `assets/icons/toolbar` folder.
  Servalan colours them to the theme as it draws them. Lucide is under the
  ISC License, Copyright (c) 2026 Lucide Icons and Contributors. Some
  icons, including `download` and `search`, are derived from Feather, under
  the MIT License, Copyright (c) 2013-present Cole Bemis. Both texts are in
  lucide-static's `LICENSE`, shipped whole beside the icons
  (`assets/icons/toolbar/LICENSE`).

## Routing engine

- **BRouter:** Servalan works out routes on your own computer with BRouter
  1.7.10, run beside the app and reachable only from it. The installers carry
  BRouter's routing-only jar, unmodified from its release
  (https://github.com/abrensch/brouter/releases/tag/v1.7.10), with its stock
  profiles, and no map data. BRouter is under the MIT licence (full text in
  `BRouter-LICENSE.txt`):

  Copyright (c) 2019 BRouter contributors

- **Servalan's routing profiles:** `servalan-cycling.brf`,
  `servalan-roads.brf` and `servalan-walking.brf` (in the app's
  `assets/routing_profiles` folder) are Servalan's own, derived from BRouter
  1.7.10's stock profiles `gravel.brf` (by quaelnix), `trekking.brf` and
  `hiking-mountain.brf` (by Poutnik), which are part of BRouter and under its
  MIT licence, above; `servalan-roads.brf` is derived from
  `servalan-cycling.brf`, and so from `gravel.brf` and `trekking.brf`. BRouter's
  `lookups.dat` sits beside them, unchanged. The derived profiles are under
  the same MIT licence, with BRouter's copyright notice kept.

- **Eclipse Temurin:** BRouter runs on a Java runtime made from Eclipse
  Temurin 21.0.12.1+1 with `jlink`, keeping only the `java.base` module; it
  sits in the app's `brouter/jre` folder. Eclipse Temurin is made available
  under the terms of the GNU General Public License, version 2, with the
  Classpath Exception (full texts in `Temurin-21-LICENSE.txt`, with the
  OpenJDK assembly exception and additional licence information beside it,
  and Eclipse Temurin's own notice in `Temurin-21-NOTICE.txt`). The licences
  of the third-party code inside the runtime are in its own `legal` folder,
  `brouter/jre/legal/java.base`. Its source is at
  https://github.com/adoptium/jdk21u (tag `jdk-21.0.12.1+1`). Eclipse
  Temurin is a trademark of the Eclipse Foundation; Java is a trademark of
  Oracle Corporation.

## Data

- **OSTN15:** the OSTN15 transformation grid (`uk_os_OSTN15_NTv2_OSGBtoETRS.tif`)
  is from Ordnance Survey, converted to GeoTIFF by the PROJ project, under
  the 2-Clause BSD licence (`OSTN15-LICENSE.txt`). Servalan uses it to convert between GPS positions
  and the British National Grid.
- **OS Open Names:** the Great Britain place names the library's search
  offers (`place_names.sqlite`, from the 2026-07 release): cities, towns,
  villages and other settlements, and named landforms and water such as
  hills, valleys, headlands, islands, lakes, bays and waterfalls. Hills and
  mountains of 600 m or more are marked as such, measured with OS Terrain 50
  (2026-07 release); no heights are stored.
  Contains OS data © Crown copyright and database right 2026. From Ordnance
  Survey, under the Open Government Licence v3.0
  (https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/;
  full text in `OS-Open-Names-OGL-3.0.txt`).
- **OpenStreetMap:** map data © OpenStreetMap contributors, available under
  the Open Database Licence. The basemap's tiles come from OpenFreeMap and
  OpenMapTiles, credited on the map. A GPX download with a routed line in it
  carries this credit, with a link to the ODbL 1.0
  (https://opendatacommons.org/licenses/odbl/1-0/):

  "© OpenStreetMap contributors, ODbL 1.0"

- **Ordnance Survey:** OS maps are shown with your own OS Data Hub key, under
  Ordnance Survey's terms, with OS's logo and copyright statement on the map.
- **Copernicus DEM GLO-30:** heights for routes you draw come from the
  Copernicus DEM GLO-30 (the Copernicus WorldDEM-30), read from its open
  copy on AWS and interpolated along the route. Servalan uses it under the
  "Licence for the use of the Copernicus WorldDEM-30" (pages 22-23 of
  https://dataspace.copernicus.eu/sites/default/files/media/files/2025-06/copernicus_contributing_mission_data_access_v2_cop_dem_licenses.pdf).
  The heights are adapted from the data, so they carry these notices:

  "produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved"

  "The organisations in charge of the Copernicus programme by law or by delegation do not incur any liability for any use of the Copernicus WorldDEM-30"

  Anyone who passes these heights on, changed or not, is bound by the same
  licence terms.
- **Terrain Tiles on AWS:** heights for routes drawn before Servalan
  switched to Copernicus DEM GLO-30 come from the Terrain Tiles open dataset
  on AWS, and are kept and shown for those routes. The sources it combines
  are credited in the app while those heights are shown; the full list is at
  https://github.com/tilezen/joerd/blob/master/docs/attribution.md.
- **ESA WorldCover 2021:** where a drawn route runs through tree cover, for
  the warning that its climb may be high, Servalan reads the ESA WorldCover
  2021 land cover map (v200), from its open copy on AWS. It is under the
  Creative Commons Attribution 4.0 International licence, CC BY 4.0
  (https://creativecommons.org/licenses/by/4.0/); the dataset and its terms
  are at https://esa-worldcover.org/en/data-access. Its credit:

  "© ESA WorldCover project 2021 / Contains modified Copernicus Sentinel data (2021) processed by ESA WorldCover consortium"
