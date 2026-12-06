# PiconBrowser

Ready-built channel logos (picons) for Enigma2 receivers, used by the
[PiconBrowser plugin](https://github.com/oe-alliance-plugins/PiconBrowser).

Most repositories build one size/style variant from [picons/picons](https://github.com/picons/picons)
plus the additional logos from [extra-logos](https://github.com/PiconBrowser/extra-logos),
others republish a ready-made picon set. All publish the PNGs on GitHub Pages and run daily at 05:00 UTC.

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

## Ready-Made Picon Sets

These repositories don't build anything. They download all zips of one ready-made style (one per satellite),
merge them (if a name is in more than one zip, the newest file wins), compress the PNGs with `pngquant`
and publish them. The zips are checked daily at 05:00 UTC and only republished when one of them has changed.

| Repository | Size | Source | Build | Pages |
|---|---|---|---|---|
| [220-gio-egami-full](https://github.com/PiconBrowser/220-gio-egami-full) | 220x132 | [GioppyGio Egami, all satellites](https://gioppygio.it/egami.html) | [![Update Picons](https://github.com/PiconBrowser/220-gio-egami-full/actions/workflows/update-picons.yml/badge.svg)](https://github.com/PiconBrowser/220-gio-egami-full/actions/workflows/update-picons.yml) | [![Pages](https://github.com/PiconBrowser/220-gio-egami-full/actions/workflows/pages/pages-build-deployment/badge.svg)](https://piconbrowser.github.io/220-gio-egami-full/) |
| [220-gio-grounge-gold-full](https://github.com/PiconBrowser/220-gio-grounge-gold-full) | 220x132 | [GioppyGio Grounge Gold, all satellites](https://gioppygio.it/grounge-gold.html) | [![Update Picons](https://github.com/PiconBrowser/220-gio-grounge-gold-full/actions/workflows/update-picons.yml/badge.svg)](https://github.com/PiconBrowser/220-gio-grounge-gold-full/actions/workflows/update-picons.yml) | [![Pages](https://github.com/PiconBrowser/220-gio-grounge-gold-full/actions/workflows/pages/pages-build-deployment/badge.svg)](https://piconbrowser.github.io/220-gio-grounge-gold-full/) |
| [220-gio-elegant-nero-full](https://github.com/PiconBrowser/220-gio-elegant-nero-full) | 220x132 | [GioppyGio Elegant Nero, all satellites](https://gioppygio.it/elegant-nero.html) | [![Update Picons](https://github.com/PiconBrowser/220-gio-elegant-nero-full/actions/workflows/update-picons.yml/badge.svg)](https://github.com/PiconBrowser/220-gio-elegant-nero-full/actions/workflows/update-picons.yml) | [![Pages](https://github.com/PiconBrowser/220-gio-elegant-nero-full/actions/workflows/pages/pages-build-deployment/badge.svg)](https://piconbrowser.github.io/220-gio-elegant-nero-full/) |
| [220-gio-silver-full](https://github.com/PiconBrowser/220-gio-silver-full) | 220x132 | [GioppyGio Silver, all satellites](https://gioppygio.it/silver-1.html) | [![Update Picons](https://github.com/PiconBrowser/220-gio-silver-full/actions/workflows/update-picons.yml/badge.svg)](https://github.com/PiconBrowser/220-gio-silver-full/actions/workflows/update-picons.yml) | [![Pages](https://github.com/PiconBrowser/220-gio-silver-full/actions/workflows/pages/pages-build-deployment/badge.svg)](https://piconbrowser.github.io/220-gio-silver-full/) |
| [220-gio-trs-gold-full](https://github.com/PiconBrowser/220-gio-trs-gold-full) | 220x132 | [GioppyGio TRS Gold, all satellites](https://gioppygio.it/trs-gold.html) | [![Update Picons](https://github.com/PiconBrowser/220-gio-trs-gold-full/actions/workflows/update-picons.yml/badge.svg)](https://github.com/PiconBrowser/220-gio-trs-gold-full/actions/workflows/update-picons.yml) | [![Pages](https://github.com/PiconBrowser/220-gio-trs-gold-full/actions/workflows/pages/pages-build-deployment/badge.svg)](https://piconbrowser.github.io/220-gio-trs-gold-full/) |
| [220-gio-ful-trs-full](https://github.com/PiconBrowser/220-gio-ful-trs-full) | 220x132 | [GioppyGio Ful-Trs, all satellites](https://gioppygio.it/ful-trs-1.html) | [![Update Picons](https://github.com/PiconBrowser/220-gio-ful-trs-full/actions/workflows/update-picons.yml/badge.svg)](https://github.com/PiconBrowser/220-gio-ful-trs-full/actions/workflows/update-picons.yml) | [![Pages](https://github.com/PiconBrowser/220-gio-ful-trs-full/actions/workflows/pages/pages-build-deployment/badge.svg)](https://piconbrowser.github.io/220-gio-ful-trs-full/) |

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
| `/info/set.json` | Set description (id, title, size, style, sample picon, file count, update time, source) |
| `/info/srefs.map` | Service reference → logo name (from extra-logos, or for the PNGs of a ready-made set that are named after a service reference) |

## Sets Index

`https://raw.githubusercontent.com/PiconBrowser/.github/sets/sets.json` lists every repository that publishes
`info/set.json`, together with its Pages URL. It is rebuilt daily at 06:00 UTC, so a new set shows up there
without any change to this list.
