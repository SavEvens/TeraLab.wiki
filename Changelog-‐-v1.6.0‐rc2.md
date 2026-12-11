# Changelog ‐ v1.6.0‐rc2

This changelog covers the v1.6.0-rc2 release, the second v1.6.0 release candidate. It supersedes v1.6.0-rc1 and is a prerelease for review and testing, not the final v1.6.0 release.

**Previous release:** v1.6.0-rc1 (2026-12-09)

## Highlights

- Escape dynamic server and form values at the addressed legacy-UI DOM-XSS sinks with a shared `escapeHtml()` helper, with regression tests for the helper and each site.

- Update the vendored Bootstrap copy from 3.3.5 to the official 3.4.1 files, addressing CVE-2018-14040, CVE-2018-14041, CVE-2018-14042, CVE-2018-20677 and CVE-2019-8331.

- Remove the per-lab cap of 64 nodes, so labs with more than 64 nodes (for example 100) are now accepted. The 64-network and 16-interface per-node caps are unchanged.

- Fix an editor crash where selecting a node with an ISO attached crashed the Inspector and its image picker never rendered.

- Replace the invalid saved-HTML `bootstrap-select` CSS with the genuine upstream 1.7.5 file, fix EJS template-extension matching, and record the vendored MIT licences in `LICENSES/MIT.txt`, `NOTICE` and `PROVENANCE.md`.

## Security hardening

- A shared `escapeHtml()` helper (`html/themes/default/js/escape.js`, loaded before the legacy theme scripts) now escapes dynamic server/form values at the addressed DOM-XSS sinks: message severity/text, modal titles and properties, node names, the context-menu title, the node form, picture name/map/URL attributes, lab-preview fields, the lab-open data path, node interface capture entries and custom shape/text HTML, plus the node id interpolated into the status-icon class. Caller-built HTML (modal body/footer, context-menu body, picture image-map markup) is intentionally left as HTML; only the dynamic values interpolated into it at those sites are escaped, with regression tests for the helper and each site.

- Vendored Bootstrap is updated from 3.3.5 to the official 3.4.1 distribution files (CSS, JS, theme and source maps). The vendored copy addresses CVE-2018-14040, CVE-2018-14041, CVE-2018-14042, CVE-2018-20677 and CVE-2019-8331. Vendored jQuery remains 1.11.3, which satisfies Bootstrap 3.4.1's jQuery requirement.

## Reliability and bug fixes

### Editor and lab lifecycle

- Selecting a node with an ISO attached crashed the Inspector (an undefined helper in its ISO warning branch), so the inspector and its image picker never rendered for such nodes. The helper is restored; the unmapped-ISO warning now appears only when the stored ISO matches no ISO image.

### Labs and limits

- The per-lab cap of 64 nodes is removed: labs with more than 64 nodes (for example 100 nodes) are now accepted on JSON create/save, YAML import/apply and `.unl` import. The 64-network and 16-interface per-node caps are unchanged.

## Vendored libraries and licensing

- The vendored `bootstrap-select.min.css` (previously a saved HTML page, not CSS) is replaced with the genuine upstream bootstrap-select v1.7.5 CSS; the vendored JS was already byte-identical to that release.

- The vendored EJS `set_options` helper now regex-escapes the complete template extension before building its match pattern (the previous replace was a no-op and left other metacharacters unescaped).

- The MIT licence texts for Bootstrap, jQuery, bootstrap-select and the EJS snapshot are collected in `LICENSES/MIT.txt`, with provenance recorded in `NOTICE`, `PROVENANCE.md` and the Debian copyright file. The vendored files remain MIT-licensed and are not relicensed; vendored-library regression tests cover the shipped files.

## Upgrade and compatibility notes

- **Plan a maintenance window.** Stop running labs before upgrading, and back up `/etc/teralab` and `/var/lib/teralab`; see the [upgrade guide](https://github.com/SavEvens/TeraLab/blob/v1.6.0-rc2/docs/UPGRADE.md).

- **No new API route, database migration, `.unl` format change or installer-behaviour change since v1.6.0-rc1.** The one API behaviour change is the removed 64-node-per-lab cap described above.

- **Migrations from rc1 still apply.** The two migrations introduced in v1.6.0-rc1 since v1.5.8 still apply when upgrading from v1.5.8; see the [upgrade guide](https://github.com/SavEvens/TeraLab/blob/v1.6.0-rc2/docs/UPGRADE.md) and [Changelog ‐ v1.6.0‐rc1](https://github.com/SavEvens/TeraLab/wiki/Changelog-%E2%80%90-v1.6.0%E2%80%90rc1).

- **Package and API versions.** The Debian package is `teralab_1.6.0~rc2-1_amd64.deb` (Debian 13, amd64) and the API version is `1.6.0-rc2`. Full comparison: [v1.6.0-rc1...v1.6.0-rc2](https://github.com/SavEvens/TeraLab/compare/v1.6.0-rc1...v1.6.0-rc2).

## Development and release infrastructure

- A **Publish release** workflow (`workflow_dispatch`) validates a release tag, verifies exactly one `.deb` and one `.sha256` asset, un-drafts the release idempotently and dispatches the APT repository publish; the maintainer flow is documented in `INSTALL.md` and covered by workflow-contract tests.

- The top-level README is rewritten for v1.6.0 and moved from `README` to `README.md`.

- The legacy-UI escaping tests and vendored-library tests are wired into the test gate and CI fixture checkouts.