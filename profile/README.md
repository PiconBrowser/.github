# PiconBrowser

Ready-built channel logos (picons) for Enigma2 receivers, used by the
[PiconBrowser plugin](https://github.com/oe-alliance-plugins/PiconBrowser).

Each repository builds one size/style variant from [picons/picons](https://github.com/picons/picons)
plus the additional logos from [extra-logos](https://github.com/PiconBrowser/extra-logos),
and publishes the PNGs on GitHub Pages. The builds run daily at 05:00 UTC.

## Picon Repositories

| Repository | Size | Logo area | Type | Background | Build | Pages |
|---|---|---|---|---|---|---|
| [100-dark-blue](https://github.com/PiconBrowser/100-dark-blue) | 100x60 | 86x46 | dark | blue | [![Update Picons](https://github.com/PiconBrowser/100-dark-blue/actions/workflows/update-picons.yml/badge.svg)](https://github.com/PiconBrowser/100-dark-blue/actions/workflows/update-picons.yml) | [![Pages](https://github.com/PiconBrowser/100-dark-blue/actions/workflows/pages/pages-build-deployment/badge.svg)](https://piconbrowser.github.io/100-dark-blue/) |
| [100-dark-transparent](https://github.com/PiconBrowser/100-dark-transparent) | 100x60 | 86x46 | dark | transparent | [![Update Picons](https://github.com/PiconBrowser/100-dark-transparent/actions/workflows/update-picons.yml/badge.svg)](https://github.com/PiconBrowser/100-dark-transparent/actions/workflows/update-picons.yml) | [![Pages](https://github.com/PiconBrowser/100-dark-transparent/actions/workflows/pages/pages-build-deployment/badge.svg)](https://piconbrowser.github.io/100-dark-transparent/) |
| [100-light-transparent](https://github.com/PiconBrowser/100-light-transparent) | 100x60 | 86x46 | light | transparent | [![Update Picons](https://github.com/PiconBrowser/100-light-transparent/actions/workflows/update-picons.yml/badge.svg)](https://github.com/PiconBrowser/100-light-transparent/actions/workflows/update-picons.yml) | [![Pages](https://github.com/PiconBrowser/100-light-transparent/actions/workflows/pages/pages-build-deployment/badge.svg)](https://piconbrowser.github.io/100-light-transparent/) |
| [220-dark-blue](https://github.com/PiconBrowser/220-dark-blue) | 220x132 | 190x102 | dark | blue | [![Update Picons](https://github.com/PiconBrowser/220-dark-blue/actions/workflows/update-picons.yml/badge.svg)](https://github.com/PiconBrowser/220-dark-blue/actions/workflows/update-picons.yml) | [![Pages](https://github.com/PiconBrowser/220-dark-blue/actions/workflows/pages/pages-build-deployment/badge.svg)](https://piconbrowser.github.io/220-dark-blue/) |
| [220-dark-transparent](https://github.com/PiconBrowser/220-dark-transparent) | 220x132 | 190x102 | dark | transparent | [![Update Picons](https://github.com/PiconBrowser/220-dark-transparent/actions/workflows/update-picons.yml/badge.svg)](https://github.com/PiconBrowser/220-dark-transparent/actions/workflows/update-picons.yml) | [![Pages](https://github.com/PiconBrowser/220-dark-transparent/actions/workflows/pages/pages-build-deployment/badge.svg)](https://piconbrowser.github.io/220-dark-transparent/) |
| [220-light-transparent](https://github.com/PiconBrowser/220-light-transparent) | 220x132 | 190x102 | light | transparent | [![Update Picons](https://github.com/PiconBrowser/220-light-transparent/actions/workflows/update-picons.yml/badge.svg)](https://github.com/PiconBrowser/220-light-transparent/actions/workflows/update-picons.yml) | [![Pages](https://github.com/PiconBrowser/220-light-transparent/actions/workflows/pages/pages-build-deployment/badge.svg)](https://piconbrowser.github.io/220-light-transparent/) |
| [400-dark-blue](https://github.com/PiconBrowser/400-dark-blue) | 400x240 | 370x210 | dark | blue | [![Update Picons](https://github.com/PiconBrowser/400-dark-blue/actions/workflows/update-picons.yml/badge.svg)](https://github.com/PiconBrowser/400-dark-blue/actions/workflows/update-picons.yml) | [![Pages](https://github.com/PiconBrowser/400-dark-blue/actions/workflows/pages/pages-build-deployment/badge.svg)](https://piconbrowser.github.io/400-dark-blue/) |
| [400-dark-transparent](https://github.com/PiconBrowser/400-dark-transparent) | 400x240 | 370x210 | dark | transparent | [![Update Picons](https://github.com/PiconBrowser/400-dark-transparent/actions/workflows/update-picons.yml/badge.svg)](https://github.com/PiconBrowser/400-dark-transparent/actions/workflows/update-picons.yml) | [![Pages](https://github.com/PiconBrowser/400-dark-transparent/actions/workflows/pages/pages-build-deployment/badge.svg)](https://piconbrowser.github.io/400-dark-transparent/) |
| [400-light-transparent](https://github.com/PiconBrowser/400-light-transparent) | 400x240 | 370x210 | light | transparent | [![Update Picons](https://github.com/PiconBrowser/400-light-transparent/actions/workflows/update-picons.yml/badge.svg)](https://github.com/PiconBrowser/400-light-transparent/actions/workflows/update-picons.yml) | [![Pages](https://github.com/PiconBrowser/400-light-transparent/actions/workflows/pages/pages-build-deployment/badge.svg)](https://piconbrowser.github.io/400-light-transparent/) |

## Extra Logos

| Repository | Content |
|---|---|
| [extra-logos](https://github.com/PiconBrowser/extra-logos) | Additional logos not available in picons/picons, and `srefs.map` (service reference → logo) |

Logos from `extra-logos/logos/` are merged into `build-source/logos/` of every picon repository.
A logo with the same name as an upstream one overrides it.

## Published Files

Every picon repository publishes on `https://piconbrowser.github.io/<repository>/`:

| Path | Content |
|---|---|
| `/<logoname>.png` | Channel logo |
| `/info/files.md5` | MD5 checksums of all PNGs |
| `/info/files.map` | Service name → logo name (only where they differ) |
| `/info/srefs.map` | Service reference → logo name (from extra-logos) |
