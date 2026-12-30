# Third-Party Notices / 第三方许可与来源说明

This repository and the unsigned side-load package distribute or link third-party software and
resources. Keep the notices/licenses below with any redistribution. Engineering summary, not
legal advice.

## 1. DeepSeek Harness (DSH) code, UI and resources

- `@deepseek-ai/dsh-*`, `cordis*`, `cosmokit*`, DSH Web UI bundle and built-in MCP components
  (`@deepseek-ai/dsh-mcp-*`, `@modelcontextprotocol/core|client|server` are MIT) are open-source;
  Main runtime packages are **MIT**, © 2026 DeepSeek. Preserve
  `licenses/DeepSeek-Harness-MIT.txt`, `licenses/embedded-runtime/` and licenses embedded in the
  package.
- Official DSH/DeepSeek app icons, UI icons/favicons, Montserrat fonts, connector logos/previews,
  mascot/artwork, onboarding/plugin assets are retained from the official MIT/open-source DSH
  distribution for the original look. Montserrat font files are under **SIL OFL 1.1**
  (`licenses/Montserrat-OFL.txt`).
- Exceptions in runtime packages: `@deepseek-ai/libreoffice-kit` 0.2.5 (**MPL-2.0**),
  `@deepseek-ai/libreoffice-kit-wasm` 0.2.4 (**MPL-2.0**), `@deepseek-ai/node-addon-system` 0.1.2
  (**BSD-3-Clause**).
- Modified runtime files remain under upstream MIT/MPL/BSD terms. Internal package identifiers
  `@deepseek-ai/*` remain technical names only.

## 2. LibreOffice Kit / Office WASM — MPL-2.0

- Packages: `libreoffice-kit` / `libreoffice-kit-wasm`; notices in `licenses/office-wasm/`
  (`LICENSE` includes MPL-2.0 + LibreOffice third-party notices, `NOTICE`,
  `DeepSeek-Harness-MIT.txt`).
- **How to use legally**: MPL-2.0 is file-level copyleft. You may combine it with closed-source
  code; keep copyright/license/NOTICE files; if you modify MPL-covered files or distribute their
  binaries, make the corresponding source of those files available (or include a source archive /
  written offer) and do not restrict recipients' MPL rights. Our build patches `libreoffice-kit`
  loader files for OHOS lazy loading; provide those modified source files/patches with any binary
  release. Upstream: https://github.com/deepseek-ai/dsh-libreoffice-kit .

## 3. `@img/sharp-wasm32` 0.35.5 — LGPL-3.0-or-later component

- License: **Apache-2.0 AND LGPL-3.0-or-later AND MIT**; notices `licenses/sharp-wasm32-*`;
  upstream https://github.com/lovell/sharp .
- **How to use legally**: keep license/copyright notices; distribute the LGPL part as a separate,
  replaceable module (WASM file is separate in runtime), allow relinking/replacement, provide
  corresponding source for the LGPL component and our modifications (if any), or a valid written
  offer; do not forbid reverse engineering for debugging modifications. If you do not want LGPL
  obligations, remove sharp from the runtime and drop image-processing features that depend on it.

## 4. Termony native tools (`dsh-ohos-tools`) — GPL/LGPL/MIT

- Source: https://github.com/TermonyHQ/Termony commit
  `eec5d93d35b4909fa7d1c5c8e56bb04621a4071e`; licenses/provenance under `licenses/native-tools/`.
- Bundled tools/libs include bash, git, curl, make, tar, xz, zstd, openssl, libidn2, libunistring,
  expat, rsync, apk-tools etc. with GPL-2.0-family, LGPL, MIT/BSD/Apache/Zlib licenses.
- **How to use legally**: distribute license texts with binaries; provide corresponding source
  (or a valid written source offer) for GPL/LGPL binaries at the pinned Termony commit and its
  upstream sources; publish modifications to GPL files under GPL. Our app code invokes these as
  separate executables; keep them as an aggregate and do not incorporate GPL code into
  closed-source first-party code.

## 5. Alpine 3.25 minirootfs (`rootfs.tar.gz`) — GPL/LGPL etc.

`licenses/rootfs-packages.json` lists 22 Alpine packages (busybox/apk-tools/alpine-baselayout/
scanelf GPL-2.0-only; musl MIT/BSD/GPL parts; openssl Apache-2.0; ca-certificates MPL/MIT; jq MIT;
file/libmagic/oniguruma BSD; zip/unzip Info-ZIP/custom; zlib Zlib). The archive lacks license
texts; ship `THIRD_PARTY_NOTICES.md` + JSON inventory + GPL-2.0 text
(`licenses/native-tools/licenses/native-tools/git-COPYING`) and provide Alpine aports 3.25-stable
source links/offer (or source archive) for GPL/LGPL binaries. Keep the minirootfs as separate
unmodified programs; modifications to GPL packages must be released under GPL.

## 6. Python / npm / pnpm / ripgrep

Python 3.12 + pip (PSF + vendored licenses; `licenses/native-tools-embedded/`), npm (Artistic-2.0),
pnpm 10.34.5 (MIT + MIT/ISC/BlueOak/Apache/BSD deps), ripgrep (`vscode-ripgrep` MIT). Inventory:
`licenses/runtime-packages.json` (753 rows); license file list inside HAP:
`licenses/runtime-license-files.txt`; full embedded license texts: `licenses/embedded-runtime/`.

## 7. Connector CLIs

`@wecom/cli` / `@wecom/cli-linux-arm64` 1.3.4 (MIT, © 2026 WeCom), `@larksuite/cli` 1.0.100 (MIT,
© 2026 Lark Technologies), `@tencentcloud/tmeet` v1.1.3 (MIT, © 2026 Tencent),
`@deepseek-ai/dsh-dingtalk` (`dws`, MIT, © 2026 DeepSeek), GitHub CLI 2.106.0 (MIT, © GitHub,
Inc.; `licenses/gh-CLI-LICENSE.txt`). Their logos/previews remain as part of the official DSH
connector UI for interoperability/nominative use; product names/logos belong to their owners.

## 8. Trademarks / unofficial status

DSH HarmonyOS is an unofficial community port. DeepSeek/DSH and connector/product names and logos
(WeCom, Lark/Feishu, DingTalk, Tencent Meeting, Notion, Linear, GitHub, etc.) are trademarks of
their respective owners. They are used to identify the upstream project and compatibility; this
project is not affiliated with or endorsed by DeepSeek or connector vendors. For public/open
distribution, keep a clear unofficial-port disclaimer and follow brand/trademark policies; obtain
permission if required.

## 9. Unsigned package verification (0.4.0 / 0.4.3)

`DSH-HarmonyOS-0.4.0-unsigned.hap` (`179,468,921 B`, SHA-256
`2c059cc164b4cbce3bb2999a956e01f24ea51b9ebfad5af2bccc8cfcfa141219`): no outer/embedded HAP
signature, no META-INF signature entries, no `.p7b`/`.p12`/`.cer` signing credentials, no private
key, no developer/device identifiers. Contains all 19 declared permissions. Public CA trust
stores from bundled runtimes remain.

`DSH-HarmonyOS-0.4.3-unsigned.hap` (`213,933,671 B`, SHA-256
`0dc02f731b4ef5174bd8bd577c2e567eebb3fed25a600289c906aef1cce8374d`): no HAP signing block or META-INF signature entries,
no `.p7b`/`.p12`/`.cer` signing credentials, no private key, no developer/device identifiers.
Contains all 20 declared permissions. Public CA trust stores from bundled runtimes remain.
