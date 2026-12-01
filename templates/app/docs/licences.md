# Licences

This page lists everything in this repository with its source and licence. The short version:

- **Code:** GNU AGPL version 3 only (`AGPL-3.0-only`), with an [additional permission](../ADDITIONAL-PERMISSION.md) for Google Play client libraries.
- **Data:** each data file has its own licence, listed below.
- **Fonts:** SIL Open Font License 1.1.
- **Names, icons and brand art:** not licensed, except the permissions in [TRADEMARKS.md](https://github.com/goose-flock/.github/blob/main/TRADEMARKS.md).
- **Documentation** (`README.md` and the Markdown files under `docs/`; not comments in source files): CC BY 4.0, except the names, the goose mark, wordmarks, app icons, splash art and screenshots showing them, which are not licensed (TRADEMARKS.md).

Copyright (C) 2026 Goose Data SRL, unless a row below says otherwise.

<!-- MAINTAINER: keep the rows that apply to this app, delete the rest, and add a row for
     every other third-party file. Replace every <path>. -->

## Code

| What | Source | Licence |
|---|---|---|
| This app's source code | Goose Data SRL | [AGPL-3.0-only](../LICENSE) with the [Google Play additional permission](../ADDITIONAL-PERMISSION.md) |
| Shared Goose Flock packages (vendored in `<path>`) | [goose-flock/<packages repo>](https://github.com/goose-flock/<packages repo>) | Apache-2.0 |
| npm dependencies | see `package.json` and `package-lock.json` | each package's own licence |

## Data

| What | Source | Licence |
|---|---|---|
| Repr exercise catalog (`<path>`) | Based on [free-exercise-db](https://github.com/yuhonas/free-exercise-db) by yuhonas and contributors | Source: [Unlicense](https://unlicense.org). Our edits and additions: Goose Data SRL dedicates them under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/), stated in `<path>/DATA-NOTICE.md` |
| Nibbl food data from Open Food Facts (`<path>/starter-off.json`) | [Open Food Facts](https://world.openfoodfacts.org) | Contains information from Open Food Facts, made available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Individual contents under the [Database Contents License (DbCL) 1.0](https://opendatacommons.org/licenses/dbcl/1-0/) |
| Nibbl food data from USDA (`<path>/starter-usda.json`, `<path>/generic.json`) | [USDA FoodData Central](https://fdc.nal.usda.gov). Cite as: U.S. Department of Agriculture, Agricultural Research Service. FoodData Central, <year>. fdc.nal.usda.gov | Public domain; published here under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/) |

The Open Food Facts file is kept separate from all other data on purpose, so that the ODbL share-alike terms apply to that file only. If you change it and publish the result, publish your changed file under the ODbL as well. The file carries its own attribution and licence field, and the app's Open Food Facts credit names the ODbL with its URI, because the app contains the database.

## Fonts

| What | Source | Licence |
|---|---|---|
| Archivo (`<path>`) | [Omnibus-Type/Archivo](https://github.com/Omnibus-Type/Archivo), Copyright 2020 The Archivo Project Authors | [SIL Open Font License 1.1](<path>/OFL.txt) |
| <Noto Sans, if bundled> (`<path>`) | [notofonts](https://github.com/notofonts/latin-greek-cyrillic), Copyright <year> The Noto Project Authors | [SIL Open Font License 1.1](<path>/OFL.txt) |

## Icons and brand

| What | Source | Licence |
|---|---|---|
| App name, the goose mark, wordmarks, app icon, splash and launch art (`<path>`) | Goose Data SRL | All rights reserved, except the permissions in [TRADEMARKS.md](https://github.com/goose-flock/.github/blob/main/TRADEMARKS.md) |
| <Interface icon set, if any> (`<path>`) | <source> | <licence> |

Forks must replace the app icon, the splash art and the goose mark, and use their own name and package id.

## Documentation

| What | Source | Licence |
|---|---|---|
| `README.md` and the Markdown files under `docs/` (not comments in source files) | Goose Data SRL | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), except the names, the goose mark, wordmarks, app icons, splash art and screenshots showing them, which are not licensed ([TRADEMARKS.md](https://github.com/goose-flock/.github/blob/main/TRADEMARKS.md)) |
