# Licence templates

Files to copy into each public goose-flock repository before it opens. This folder is for maintainers; it is not part of any app.

CONTRIBUTING.md, CODE_OF_CONDUCT.md, SECURITY.md and the issue and pull request templates live once in this `.github` repository. Once this repository is public, GitHub uses them as defaults for every repository of the organisation that has no file of its own, so do not copy them.

CLA.md and TRADEMARKS.md are not GitHub default files: they are not inherited. Every repository links to them here (`https://github.com/goose-flock/.github/blob/main/CLA.md` and `.../TRADEMARKS.md`); keep those paths stable.

## Apps (repr, runr, nibbl, recpy, pantri)

| Template | Goes to | What to do |
|---|---|---|
| `app/LICENSE` | `LICENSE` | Copy unchanged. It is the canonical AGPL-3.0 text; do not edit it, or GitHub stops detecting the licence. |
| `app/ADDITIONAL-PERMISSION.md` | `ADDITIONAL-PERMISSION.md` | Copy unchanged. |
| `app/NOTICE` | `NOTICE` | Replace `<APP NAME>`. Keep only the third-party entries that apply; fill every `<path>`. |
| `app/docs/licences.md` | `docs/licences.md` | Keep the rows that apply, add a row for every other third-party file, fill every `<path>`. |
| `app/README-licence-section.md` | a `## Licence` section near the end of `README.md` | Replace `<APP NAME>`. |

`package.json`: `"license": "AGPL-3.0-only"`.

SPDX has no identifier for our Google Play permission, so the `license` field names the base licence only; `ADDITIONAL-PERMISSION.md`, `NOTICE` and the README section carry the permission. The permission sits in its own file rather than in `LICENSE`, so that `LICENSE` stays the canonical text and GitHub keeps detecting the licence.

### Per-file notices

Section 7 of the AGPL asks that additional terms are stated in the relevant source files, or that a notice there says where to find them. The header is added to every source file in one pass before a repository opens. New source files carry it from then on, and reviewers check it. Generated files, vendored packages and build output are excluded. Start each source file with:

```
// SPDX-License-Identifier: AGPL-3.0-only
// Additional permission: see ADDITIONAL-PERMISSION.md
```

For files that cannot carry a header, add a `REUSE.toml` at the repository root, for example:

```toml
version = 1

[[annotations]]
path = "<path>/starter-off.json"
SPDX-FileCopyrightText = "Open Food Facts contributors"
SPDX-License-Identifier = "ODbL-1.0"

[[annotations]]
path = ["<path>/starter-usda.json", "<path>/generic.json"]
SPDX-FileCopyrightText = "U.S. Department of Agriculture, Agricultural Research Service"
SPDX-License-Identifier = "CC0-1.0"

[[annotations]]
path = "<path>/*.ttf"
SPDX-FileCopyrightText = "The Archivo Project Authors"
SPDX-License-Identifier = "OFL-1.1"
```

## Packages (tokens, ui-native, data-core, flock-events, flock-link, app-icons)

| Template | Goes to | What to do |
|---|---|---|
| `package/LICENSE` | `LICENSE` at the repository root, and in each published package folder | Copy unchanged. It is the canonical Apache-2.0 text. |
| `package/NOTICE` | `NOTICE`, next to each `LICENSE` | Replace `<PACKAGE NAME>`. Keep the Archivo block for ui-native only and fill its `<path>`. |

`package.json` of each package: `"license": "Apache-2.0"`.

Keep `NOTICE` short. Under section 4(d) of the Apache License every redistributor must carry its contents, so it holds only the copyright line, the trademark pointer and third-party attributions; no licence boilerplate.

app-icons: the code is Apache-2.0, but the app icons and the Goose Flock logo are brand art and stay unlicensed (see TRADEMARKS.md). Prefer shipping placeholder icons in the public package. If the brand files ship:
- keep the app-icons block of `package/NOTICE` and fill its `<path>`;
- set `package.json` to `"license": "SEE LICENSE IN NOTICE"` (or an SPDX expression such as `"Apache-2.0 AND LicenseRef-Goose-Brand"`), never plain `"Apache-2.0"`;
- say in the package README that the icon files are not under Apache-2.0.

## Data and docs

- Our own data (Repr exercise catalog edits): CC0-1.0, crediting free-exercise-db (Unlicense). Put this statement in a file named `DATA-NOTICE.md` next to the catalog (not `LICENSE.md`: nested licence files confuse licence detection):

  > The edits and additions that Goose Data SRL made to this exercise catalog are dedicated to the public domain under CC0 1.0 Universal (https://creativecommons.org/publicdomain/zero/1.0/). Goose Data SRL is the affirmer. The catalog is based on free-exercise-db (https://github.com/yuhonas/free-exercise-db), released under the Unlicense.

- Open Food Facts rows: ODbL 1.0, contents DbCL 1.0, in their own file (`starter-off.json`). The ODbL (section 4.2) asks for its URI with the database and in the documentation, and for the source's notices to be kept:
  - `starter-off.json` keeps an in-file attribution and licence field with "Contains information from Open Food Facts", the ODbL URI (https://opendatacommons.org/licenses/odbl/1-0/), the DbCL URI (https://opendatacommons.org/licenses/dbcl/1-0/) and any notices carried over from Open Food Facts.
  - The in-app Open Food Facts credit line names the ODbL with its URI, because the APK conveys the database.
  - The file holds no Open Food Facts images (those are CC BY-SA, not ODbL).
- USDA FoodData Central rows: public domain, published as CC0-1.0, in a separate file (`starter-usda.json`, `generic.json`), with the citation FoodData Central asks for: "U.S. Department of Agriculture, Agricultural Research Service. FoodData Central, <year>. fdc.nal.usda.gov." No value, name or portion that comes from Open Food Facts belongs in these files; such rows go in the ODbL file.
- Fonts (Archivo, Noto Sans): SIL OFL 1.1, with their `OFL.txt` next to the font files. The OFL requires the copyright notice and licence with every copy, including the APK: ship `OFL.txt` in the app assets or show it on the in-app licences screen. Subsetting is fine only for fonts that declare no Reserved Font Name; Archivo declares none, check Noto Sans's `OFL.txt` before subsetting it.
- Documentation (`README.md` and Markdown under `docs/`, not source comments): CC BY 4.0, except the names, the Goose Flock logo, app icons, splash art and screenshots showing them.

## Source texts

| File | Source | sha256 |
|---|---|---|
| `app/LICENSE` | https://www.gnu.org/licenses/agpl-3.0.txt | `0d96a4ff68ad6d4b6f1f30f713b18d5184912ba8dd389f86aa7710db079abcb0` |
| `package/LICENSE` | https://www.apache.org/licenses/LICENSE-2.0.txt | `cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30` |
| `LICENSE` (root of this repository) | https://creativecommons.org/licenses/by/4.0/legalcode.txt | `9ba9550ad48438d0836ddab3da480b3b69ffa0aac7b7878b5a0039e7ab429411` |
