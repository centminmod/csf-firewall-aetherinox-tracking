# Aetherinox CSF Firewall Fork - Change Documentation

This document tracks all changes between the official CSF Firewall v15.00 (GPLv3) and the Aetherinox fork.

## Summary

| Category          | Count |
| ----------------- | ----- |
| Modified files    | 176   |
| New files         | 52    |
| Files removed     | 0     |
| Total differences | 228   |

**Fork Repository:** <https://github.com/Aetherinox/csf-firewall>

**Official CSF Repository:** <https://github.com/centminmod/configserver-scripts>

---

## Repository State (as of 2026-12-22)

| Repository | HEAD Commit | Date | Message |
|------------|-------------|------|---------|
| Official CSF | [`2a55e45`](https://github.com/centminmod/configserver-scripts/commit/2a55e45) | 2026-12-22 | Merge pull request #1 from centminmod/csf-v15-cve-patches |
| Aetherinox Fork | [`109d7a215`](https://github.com/Aetherinox/csf-firewall/commit/109d7a215) | 2026-12-20 | fix(security): sanitize plain text logs for `upgrade` page |

**Patched v15.00 copy (2026-12-22):** the official repository now also has `csf-patched/` and
`csf-patched.tgz`, a separate copy of v15.00 with fixes for three CVEs
([`9ca0be6`](https://github.com/centminmod/configserver-scripts/commit/9ca0be6), merged in
[`2a55e45`](https://github.com/centminmod/configserver-scripts/commit/2a55e45)). `csf/` and `csf.tgz` are
unchanged since [`4793f7c`](https://github.com/centminmod/configserver-scripts/commit/4793f7c), so every
comparison in this document still uses the original v15.00 code.

**Tracking source (2026-10):** fork HEAD is taken from `Aetherinox/csf-firewall`
(`upstream/main`) directly, because the `centminmod/csf-firewall-aetherinox` mirror can
lag (48 commits behind on 2026-10-02; level with upstream on 2026-12-22).

**History rewrite (2026-02):** the fork rewrote its git history around February 2026;
every rewritten commit carries a `Former-commit-id:` trailer pointing at its
pre-rewrite hash. All commit hashes and links in this document were remapped to the
rewritten (current) hashes on 2026-07-05. The pre-rewrite history is preserved locally
under the `backup-fork-premirror` tag (old HEAD `f84e91111`, 2026-01-29).

---

## Release History

The Aetherinox fork maintains versioned releases. See [all releases](https://github.com/Aetherinox/csf-firewall/tags).

| Version | Date | Commit |
|---------|------|--------|
| [16.04](https://github.com/Aetherinox/csf-firewall/releases/tag/16.04) | 2026-12-21 | [`109d7a215`](https://github.com/Aetherinox/csf-firewall/commit/109d7a215) |
| [16.03](https://github.com/Aetherinox/csf-firewall/releases/tag/16.03) | 2026-12-19 | [`98e1bb2dc`](https://github.com/Aetherinox/csf-firewall/commit/98e1bb2dc) |
| [16.02](https://github.com/Aetherinox/csf-firewall/releases/tag/16.02) | 2026-12-16 | [`5d04470fc`](https://github.com/Aetherinox/csf-firewall/commit/5d04470fc) |
| [16.01](https://github.com/Aetherinox/csf-firewall/releases/tag/16.01) | 2026-12-08 | [`058b7d2ca`](https://github.com/Aetherinox/csf-firewall/commit/058b7d2ca) |
| [16.00](https://github.com/Aetherinox/csf-firewall/releases/tag/16.00) | 2026-12-07 | [`c10f466a0`](https://github.com/Aetherinox/csf-firewall/commit/c10f466a0) |
| [15.10](https://github.com/Aetherinox/csf-firewall/releases/tag/15.10) | 2026-02-28 | [`4260bc811`](https://github.com/Aetherinox/csf-firewall/commit/4260bc811) |
| [15.09](https://github.com/Aetherinox/csf-firewall/releases/tag/15.09) | 2026-02-23 | [`ba68270c4`](https://github.com/Aetherinox/csf-firewall/commit/ba68270c4) |
| [15.08](https://github.com/Aetherinox/csf-firewall/releases/tag/15.08) | 2025-12-13 | [`0c91771d4`](https://github.com/Aetherinox/csf-firewall/commit/0c91771d4) |
| [15.07](https://github.com/Aetherinox/csf-firewall/releases/tag/15.07) | 2025-10-24 | [`37aa56ea0`](https://github.com/Aetherinox/csf-firewall/commit/37aa56ea0) |
| [15.06](https://github.com/Aetherinox/csf-firewall/releases/tag/15.06) | 2025-10-16 | [`917d74ae3`](https://github.com/Aetherinox/csf-firewall/commit/917d74ae3) |
| [15.05](https://github.com/Aetherinox/csf-firewall/releases/tag/15.05) | 2025-10-16 | [`8f5fe75ba`](https://github.com/Aetherinox/csf-firewall/commit/8f5fe75ba) |
| [15.04](https://github.com/Aetherinox/csf-firewall/releases/tag/15.04) | 2025-10-15 | [`e71a363a9`](https://github.com/Aetherinox/csf-firewall/commit/e71a363a9) |
| [15.03](https://github.com/Aetherinox/csf-firewall/releases/tag/15.03) | 2025-10-15 | [`f736468b4`](https://github.com/Aetherinox/csf-firewall/commit/f736468b4) |
| [15.02](https://github.com/Aetherinox/csf-firewall/releases/tag/15.02) | 2025-10-14 | [`4cf2f2089`](https://github.com/Aetherinox/csf-firewall/commit/4cf2f2089) |
| [15.01](https://github.com/Aetherinox/csf-firewall/releases/tag/15.01) | 2025-10-14 | [`4cf2f2089`](https://github.com/Aetherinox/csf-firewall/commit/4cf2f2089) |
| [15.00](https://github.com/Aetherinox/csf-firewall/releases/tag/15.00) | 2025-10-14 | [`220189209`](https://github.com/Aetherinox/csf-firewall/commit/220189209) |

---

## Change Statistics

| Metric            | Value      |
| ----------------- | ---------- |
| Lines added       | 143,271    |
| Lines removed     | 56,294     |
| Net change        | +86,977    |
| Fork size (differing files only) | 15,260 KB  |
| Official size (differing files only) | 3,020 KB   |
| Size difference   | +12,240 KB |

Note: size figures sum only the modified and new files compared between trees
(full-tree byte totals are ~20,813 KB fork vs ~8,573 KB official).

Line counts cover text files only. Binary files (5 modified, 15 new; PNG logos and
sprites) are not line-counted. Before 2026-10-02 the 525 newline bytes inside new PNGs
were counted as added lines, and the last line of 27 new text files without a final
newline was not (net -498).

### Most Changed Files (by commit count)

Ranking covers all 176 modified files (commit counts via `git log --follow` in the
fork repository). Ties are listed alphabetically.

| Rank | File                                  | Commits |
| ---- | ------------------------------------- | ------- |
| 1    | `ConfigServer/DisplayUI.pm`           | 86      |
| 2    | `csf.conf`                            | 52      |
| 3    | `csf.cwp.conf`                        | 51      |
| 4    | `csf.cyberpanel.conf`                 | 51      |
| 5    | `csf.directadmin.conf`                | 51      |
| 6    | `csf.generic.conf`                    | 51      |
| 7    | `csf.interworx.conf`                  | 51      |
| 8    | `csf.vesta.conf`                      | 51      |
| 9    | `lfd.pl`                              | 49      |
| 10   | `csf/configserver.css`                | 41      |

---

## New Files (52 files)

Files that exist only in the Aetherinox fork.

### New Perl Modules

| File | Description | Initial Commit |
|------|-------------|----------------|
| `csf-firewall-aetherinox/src/ConfigServer/JSON.pm` | Bundled JSON encode/decode module (used by sponsor/license functions) | [`7f8a50ffb`](https://github.com/Aetherinox/csf-firewall/commit/7f8a50ffb) |
| `csf-firewall-aetherinox/src/ConfigServer/Packages.pm` | Package/dependency handling module | [`858da7be3`](https://github.com/Aetherinox/csf-firewall/commit/858da7be3) |
| `csf-firewall-aetherinox/src/ConfigServer/Perl/URI.pm` | Bundled `URI::Escape` (drops external module requirement) | [`417a7e91a`](https://github.com/Aetherinox/csf-firewall/commit/417a7e91a) |
| `csf-firewall-aetherinox/src/ConfigServer/Sanitize.pm` | Output sanitization helpers (`html_escape`, `strip_ansi`) | [`7a8a80e6b`](https://github.com/Aetherinox/csf-firewall/commit/7a8a80e6b) |
| `csf-firewall-aetherinox/src/ConfigServer/Secrets.pm` | Secret registry and redaction for text, URLs, headers and config lines (71-line stub until 2026-10-28, now 5,554 lines); used by Logger, URLGet, License, ServerCheck, `csf.pl`, `csget.pl` | [`e789a9d76`](https://github.com/Aetherinox/csf-firewall/commit/e789a9d76) |
| `csf-firewall-aetherinox/src/ConfigServer/DebugLocal.pm` | Terminal-only debug and diagnostics helper; replaces `Debug.pm`, removed in [`ac5a010a1`](https://github.com/Aetherinox/csf-firewall/commit/ac5a010a1) | [`741d9aa61`](https://github.com/Aetherinox/csf-firewall/commit/741d9aa61) |
| `csf-firewall-aetherinox/src/ConfigServer/Validate.pm` | Shared input validation: ports, owners, usernames, filter characters, comments | [`baaaea9bd`](https://github.com/Aetherinox/csf-firewall/commit/baaaea9bd) |
| `csf-firewall-aetherinox/src/ConfigServer/Aegis.pm` | Privilege and file-descriptor lockdown for Messenger (3,722 lines) | [`d7af18ee5`](https://github.com/Aetherinox/csf-firewall/commit/d7af18ee5) |
| `csf-firewall-aetherinox/src/ConfigServer/LineFilter.pm` | Advanced allow/deny rule parser shared by `csf.pl` and `lfd.pl` | [`36f964e60`](https://github.com/Aetherinox/csf-firewall/commit/36f964e60) |
| `csf-firewall-aetherinox/src/ConfigServer/License.pm` | Sponsor license check, Insiders download tokens, sponsor portal sign-in | [`c7de9b22b`](https://github.com/Aetherinox/csf-firewall/commit/c7de9b22b) |

### Dark Theme Sprite Assets (10 files)

Dark-theme variants of the chosen-select sprite, added by commit
[`4d6f4f098`](https://github.com/Aetherinox/csf-firewall/commit/4d6f4f098) to all five
platform image directories (`csf/`, `da/images/`, `interworx/images/`, `ui/images/`,
`webmin/csf/images/`):

| File | Description |
|------|-------------|
| `chosen-sprite-w.png` | Dark theme sprite (×5 directories) |
| `chosen-sprite@2x-w.png` | Dark theme sprite, retina (×5 directories) |

### Branding Assets

| File | Description | Initial Commit |
|------|-------------|----------------|
| `csf-firewall-aetherinox/src/csf/csf-logo.svg` | Main CSF logo (SVG) | [`035672e46`](https://github.com/Aetherinox/csf-firewall/commit/035672e46) |
| `csf-firewall-aetherinox/src/csf/csf-logo-alt.svg` | Alternate CSF logo (SVG) | [`035672e46`](https://github.com/Aetherinox/csf-firewall/commit/035672e46) |
| `csf-firewall-aetherinox/src/csf/csf.png` | CSF logo (PNG) | [`62743b25d`](https://github.com/Aetherinox/csf-firewall/commit/62743b25d) |
| `csf-firewall-aetherinox/src/da/images/csf-logo.svg` | DirectAdmin logo | [`035672e46`](https://github.com/Aetherinox/csf-firewall/commit/035672e46) |
| `csf-firewall-aetherinox/src/da/images/csf-logo-alt.svg` | DirectAdmin alt logo | [`035672e46`](https://github.com/Aetherinox/csf-firewall/commit/035672e46) |
| `csf-firewall-aetherinox/src/da/images/csf.png` | DirectAdmin logo PNG | [`62743b25d`](https://github.com/Aetherinox/csf-firewall/commit/62743b25d) |
| `csf-firewall-aetherinox/src/interworx/images/csf-logo.svg` | InterWorx logo | [`035672e46`](https://github.com/Aetherinox/csf-firewall/commit/035672e46) |
| `csf-firewall-aetherinox/src/interworx/images/csf-logo-alt.svg` | InterWorx alt logo | [`035672e46`](https://github.com/Aetherinox/csf-firewall/commit/035672e46) |
| `csf-firewall-aetherinox/src/interworx/images/csf.png` | InterWorx logo PNG | [`62743b25d`](https://github.com/Aetherinox/csf-firewall/commit/62743b25d) |
| `csf-firewall-aetherinox/src/ui/images/csf-logo.svg` | Generic UI logo | [`035672e46`](https://github.com/Aetherinox/csf-firewall/commit/035672e46) |
| `csf-firewall-aetherinox/src/ui/images/csf-logo-alt.svg` | Generic UI alt logo | [`035672e46`](https://github.com/Aetherinox/csf-firewall/commit/035672e46) |
| `csf-firewall-aetherinox/src/ui/images/csf.png` | Generic UI logo PNG | [`62743b25d`](https://github.com/Aetherinox/csf-firewall/commit/62743b25d) |
| `csf-firewall-aetherinox/src/webmin/csf/images/csf-logo.svg` | Webmin logo | [`1baf83b4f`](https://github.com/Aetherinox/csf-firewall/commit/1baf83b4f) |
| `csf-firewall-aetherinox/src/webmin/csf/images/csf-logo-alt.svg` | Webmin alt logo | [`1baf83b4f`](https://github.com/Aetherinox/csf-firewall/commit/1baf83b4f) |
| `csf-firewall-aetherinox/src/webmin/csf/images/csf.png` | Webmin logo PNG | [`62743b25d`](https://github.com/Aetherinox/csf-firewall/commit/62743b25d) |

### JavaScript Assets

| File | Description | Initial Commit |
|------|-------------|----------------|
| `csf-firewall-aetherinox/src/csf/csf.min.js` | Minified CSF JS | [`12f9e1afc`](https://github.com/Aetherinox/csf-firewall/commit/12f9e1afc) |
| `csf-firewall-aetherinox/src/csf/csfont.min.js` | Font JavaScript | [`12c9f7c1f`](https://github.com/Aetherinox/csf-firewall/commit/12c9f7c1f) |
| `csf-firewall-aetherinox/src/da/images/csf.min.js` | DirectAdmin JS | [`12f9e1afc`](https://github.com/Aetherinox/csf-firewall/commit/12f9e1afc) |
| `csf-firewall-aetherinox/src/da/images/csfont.min.js` | DirectAdmin font JS | [`12c9f7c1f`](https://github.com/Aetherinox/csf-firewall/commit/12c9f7c1f) |
| `csf-firewall-aetherinox/src/interworx/images/csf.min.js` | InterWorx JS | [`12f9e1afc`](https://github.com/Aetherinox/csf-firewall/commit/12f9e1afc) |
| `csf-firewall-aetherinox/src/interworx/images/csfont.min.js` | InterWorx font JS | [`12c9f7c1f`](https://github.com/Aetherinox/csf-firewall/commit/12c9f7c1f) |
| `csf-firewall-aetherinox/src/ui/images/csf.min.js` | Generic UI JS | [`12f9e1afc`](https://github.com/Aetherinox/csf-firewall/commit/12f9e1afc) |
| `csf-firewall-aetherinox/src/ui/images/csfont.min.js` | Generic UI font JS | [`12c9f7c1f`](https://github.com/Aetherinox/csf-firewall/commit/12c9f7c1f) |
| `csf-firewall-aetherinox/src/webmin/csf/images/csf.min.js` | Webmin JS | [`12f9e1afc`](https://github.com/Aetherinox/csf-firewall/commit/12f9e1afc) |
| `csf-firewall-aetherinox/src/webmin/csf/images/csfont.min.js` | Webmin font JS | [`12c9f7c1f`](https://github.com/Aetherinox/csf-firewall/commit/12c9f7c1f) |

### New Shell Scripts

| File | Description | Initial Commit |
|------|-------------|----------------|
| `csf-firewall-aetherinox/src/csfpre.sh` | Pre-firewall hook script | [`62743b25d`](https://github.com/Aetherinox/csf-firewall/commit/62743b25d) |
| `csf-firewall-aetherinox/src/csfpost.sh` | Post-firewall hook script | [`62743b25d`](https://github.com/Aetherinox/csf-firewall/commit/62743b25d) |
| `csf-firewall-aetherinox/src/global.sh` | Global shell functions | [`7cb0d366a`](https://github.com/Aetherinox/csf-firewall/commit/7cb0d366a) |

### Configuration and SSL

| File | Description | Initial Commit |
|------|-------------|----------------|
| `csf-firewall-aetherinox/src/regex.txt` | Custom regex patterns | [`62743b25d`](https://github.com/Aetherinox/csf-firewall/commit/62743b25d) |
| `csf-firewall-aetherinox/src/defaults.txt` | Default values reference, read only by `ConfigServer::Config::getdefault()` (display text in `ServerCheck.pm` since 16.02; not merged into `loadconfig()`) | [`51f365ddb`](https://github.com/Aetherinox/csf-firewall/commit/51f365ddb) |
| `csf-firewall-aetherinox/src/ui/ssl-expired/server.crt` | Expired SSL cert (testing) | [`cd4a42bc4`](https://github.com/Aetherinox/csf-firewall/commit/cd4a42bc4) |
| `csf-firewall-aetherinox/src/ui/ssl-expired/server.key` | Expired SSL key (testing) | [`cd4a42bc4`](https://github.com/Aetherinox/csf-firewall/commit/cd4a42bc4) |

---

## Modified Files - Core Scripts

### csf.pl (Main Firewall Script)

**Path:** `csf-firewall-aetherinox/src/csf.pl`

**Commit History (Recent):**

| Commit      | Description                                                                              |
| ----------- | ---------------------------------------------------------------------------------------- |
| [`f0de3a1ad`](https://github.com/Aetherinox/csf-firewall/commit/f0de3a1ad) | feat(csf): add case sensitive flags for commands |
| [`c942c3984`](https://github.com/Aetherinox/csf-firewall/commit/c942c3984) | refactor(csf): use fully qualified names for packages |
| [`b0e60fa65`](https://github.com/Aetherinox/csf-firewall/commit/b0e60fa65) | refactor(csf): migrate sanitization subs to `Sanitize` module |
| [`f8bcca447`](https://github.com/Aetherinox/csf-firewall/commit/f8bcca447) | fix(csf): remove line breaks/nul bytes from cmd args |
| [`798c15a54`](https://github.com/Aetherinox/csf-firewall/commit/798c15a54) | fix(csf): update process now forces https / ssl |
| [`fdacf8d1d`](https://github.com/Aetherinox/csf-firewall/commit/fdacf8d1d) | refactor(csf): migrate ansi color codes to `Logging` module |
| [`c6d2f90cc`](https://github.com/Aetherinox/csf-firewall/commit/c6d2f90cc) | fix(cloudflare): cli joined domain args with no separator (ref #154) |
| [`83e08c04a`](https://github.com/Aetherinox/csf-firewall/commit/83e08c04a) | refactor(csf): remove repetitive code for control panel friendly name |
| [`058b7d2ca`](https://github.com/Aetherinox/csf-firewall/commit/058b7d2ca) | fix(csf): declare package `ConfigServer::Packages` ref #150 |
| [`53b091228`](https://github.com/Aetherinox/csf-firewall/commit/53b091228) | refactor(csf): include additional archive checks when updating csf from tarball |
| [`36f964e60`](https://github.com/Aetherinox/csf-firewall/commit/36f964e60) | refactor(csf): shared advanced rule processing across csf and lfd |
| [`8853f98f5`](https://github.com/Aetherinox/csf-firewall/commit/8853f98f5) | fix(ui): incorrectly adding gap between first and second line in web interface           |
| [`77df09930`](https://github.com/Aetherinox/csf-firewall/commit/77df09930) | fix(cli): detect tty for colored or clean output in responses                            |
| [`1037e4d8a`](https://github.com/Aetherinox/csf-firewall/commit/1037e4d8a) | fix(cwp): sanitize and strip color codes for cwp version status                          |
| [`814c0033c`](https://github.com/Aetherinox/csf-firewall/commit/814c0033c) | chore(csf): update log functionality output for users                                    |
| [`d5350157a`](https://github.com/Aetherinox/csf-firewall/commit/d5350157a) | style(csf): clean up command dictionary                                                  |
| [`c876be73c`](https://github.com/Aetherinox/csf-firewall/commit/c876be73c) | feat(license): add new funcs for license and insiders checks                             |
| [`ae88914a3`](https://github.com/Aetherinox/csf-firewall/commit/ae88914a3) | feat(cli): add command `--listports`, `-lp` #57                                          |
| [`5ccd44f17`](https://github.com/Aetherinox/csf-firewall/commit/5ccd44f17) | feat(cli): add command `--removeport`, `-rp` #57                                         |
| [`93055acc3`](https://github.com/Aetherinox/csf-firewall/commit/93055acc3) | feat(cli): add command `--addport`, `-ap` #57                                            |
| [`ee56d70ec`](https://github.com/Aetherinox/csf-firewall/commit/ee56d70ec) | refactor(csf): update module output for updates                                          |
| [`ac61b07ca`](https://github.com/Aetherinox/csf-firewall/commit/ac61b07ca) | feat(csf): add warning to console output when using default web ui username and password |

**Key Changes:**

- **New CLI Commands:** `--listports/-lp`, `--addport/-ap`, `--removeport/-rp` for port management (#57)
- **TTY Detection:** Colored output detection for cleaner CLI responses
- **License Functions:** New licensing and insiders check functionality
- **UI Fixes:** Web interface formatting improvements
- **Security Warning:** Console warning when using default web UI credentials
- **Updates (16.00-16.04):** `csf -u` checks the download is non-empty and a valid `.tgz`,
  and does not restart services if `install.sh` fails; version check and download use
  HTTPS unless `URLGET_SSL_DISABLED = "1"` (previously HTTP when `URLGET = "1"`)
- **Advanced rules:** parsing moved to the shared `ConfigServer/LineFilter.pm`

### lfd.pl (Login Failure Daemon)

**Path:** `csf-firewall-aetherinox/src/lfd.pl`

**Commit History:**

| Commit      | Description                                                                              |
| ----------- | ---------------------------------------------------------------------------------------- |
| [`a547e3c2c`](https://github.com/Aetherinox/csf-firewall/commit/a547e3c2c) | refactor(lfd): modernize lfd service; FQN all subs/calls |
| [`20f32c802`](https://github.com/Aetherinox/csf-firewall/commit/20f32c802) | fix(lfd): use fully qualified name for package `AbuseIP` |
| [`515f58181`](https://github.com/Aetherinox/csf-firewall/commit/515f58181) | fix(checkip): avoid creating expensive Net::IP objects in addr_parse (ref #153) |
| [`82a91fa43`](https://github.com/Aetherinox/csf-firewall/commit/82a91fa43) | fix(lfd): process tracking ignored IPs with a hex starting with a letter, or zero + letter |
| [`4aa5999fc`](https://github.com/Aetherinox/csf-firewall/commit/4aa5999fc) | fix(cpanel): detect apache status url, redact WHM private key |
| [`888886cdf`](https://github.com/Aetherinox/csf-firewall/commit/888886cdf) | fix(lfd): report `LF_DIST_INTERVAL` for FTP and SMTP login checks #149 |
| [`36f964e60`](https://github.com/Aetherinox/csf-firewall/commit/36f964e60) | refactor(csf): shared advanced rule processing across csf and lfd |
| [`4f3389e49`](https://github.com/Aetherinox/csf-firewall/commit/4f3389e49) | feat(messenger): limit repeated listener restarts |
| [`bc8974ece`](https://github.com/Aetherinox/csf-firewall/commit/bc8974ece) | refactor(lfd): improve apache 404 block handling |
| [`db2ec87cd`](https://github.com/Aetherinox/csf-firewall/commit/db2ec87cd) | feat(ui): improve client access logging |
| [`a7eb34999`](https://github.com/Aetherinox/csf-firewall/commit/a7eb34999) | fix(stats): improve lfd iptables stat errors, distinguish timeouts and errors |
| [`74ca7bbd3`](https://github.com/Aetherinox/csf-firewall/commit/74ca7bbd3) | fix(lfd): stop hourly CC ipset refill for entries without prefixes |
| [`6051e9b48`](https://github.com/Aetherinox/csf-firewall/commit/6051e9b48) | fix(lfd): refresh the mtime of zones the database has no entries for |
| [`1d1bdb41d`](https://github.com/Aetherinox/csf-firewall/commit/1d1bdb41d) | fix(lfd): lfd filter rule validation |
| [`2f10b088b`](https://github.com/Aetherinox/csf-firewall/commit/2f10b088b) | fix(lfd): add hardening for lfd iptables commands |
| [`270a66415`](https://github.com/Aetherinox/csf-firewall/commit/270a66415) | fix(lfd): set minimum value for `LF_GLOBAL` to `300` |
| [`3cfd119eb`](https://github.com/Aetherinox/csf-firewall/commit/3cfd119eb) | fix(lfd): validate and log reCAPTCHA unblock queue entries |
| [`5cf8dabc5`](https://github.com/Aetherinox/csf-firewall/commit/5cf8dabc5) | fix(lfd): prepare Messenger audit log before privilege drop |
| [`4a688f22f`](https://github.com/Aetherinox/csf-firewall/commit/4a688f22f) | fix(lfd): secure Messenger audit logging and service recovery |
| [`f6130f186`](https://github.com/Aetherinox/csf-firewall/commit/f6130f186) | fix(lfd): improve fork tracking and cleanup logging |
| [`a23ffc8cf`](https://github.com/Aetherinox/csf-firewall/commit/a23ffc8cf) | feat(lfd): add option `LFD_PROCESS_BIND` to restrict PID ownership checks to parent process |
| [`c57aa3a2f`](https://github.com/Aetherinox/csf-firewall/commit/c57aa3a2f) | fix(syntax): lfd startup syntax error                                                    |
| [`a94ca865a`](https://github.com/Aetherinox/csf-firewall/commit/a94ca865a) | chore(cfg): update `LF_INTEGRITY` minimum threshold to 120s                              |
| [`43ce1c956`](https://github.com/Aetherinox/csf-firewall/commit/43ce1c956) | refactor(generic): update interface header                                               |
| [`ac61b07ca`](https://github.com/Aetherinox/csf-firewall/commit/ac61b07ca) | feat(csf): add warning to console output when using default web ui username and password |

**Key Changes:**

- Security warning for default credentials
- Interface header refactoring with structured HTML layout (header-left/header-right divs)
- New `LFD_PROCESS_BIND` option: when `1`, only the master lfd process checks the PID
  file and performs a full shutdown; child processes log and exit individually
- `c57aa3a2f` fixes a stray `s` line that made `lfd.pl` at `da3f5c13e` fail to compile
  ("Substitution pattern not terminated"), adds missing semicolons and reformats `sub portscans`
- `LF_INTEGRITY` floor moved into `$MIN_INTEGRITY_INTERVAL = 120` (values below 120
  still revert to 300, as in official)
- `iptablescmd()` accepts an argv array (max 128 args, 4,096 chars each); legacy string
  commands still work and are marked `@todo` for removal
- Advanced allow/deny rules are validated by `LineFilter`/`Validate` before use
  (CVE-2026-65639, see the 2026-Q4 Sync section)
- `LF_GLOBAL` and `GLOBAL_DYNDNS_INTERVAL` values below 300 are raised to 300 (was: below 60)
- Country/ASN lists with no prefixes for one address family no longer trigger an hourly
  refill of every `CC_*` ipset (PR #127)
- Messenger listeners that keep failing at startup are disabled instead of looping
- Process tracking no longer skips ignored IPs whose hex form starts with a letter or `0` + letter

### csf.conf (Main Configuration)

**Path:** `csf-firewall-aetherinox/src/csf.conf`

**Commit History (Recent):**

| Commit      | Description                                                                               |
| ----------- | ----------------------------------------------------------------------------------------- |
| [`88ce496e9`](https://github.com/Aetherinox/csf-firewall/commit/88ce496e9) | chore(config): update control panel headers with link to new docs |
| [`a9a2582ea`](https://github.com/Aetherinox/csf-firewall/commit/a9a2582ea) | feat(config): add new setting `URLGET_SSL_DISABLED` |
| [`b5e5491be`](https://github.com/Aetherinox/csf-firewall/commit/b5e5491be) | chore(config): update description for setting `URLGET` |
| [`821a8e817`](https://github.com/Aetherinox/csf-firewall/commit/821a8e817) | fix(conf):  re-write poor description for setting `UI_BLOCK_PRIVATE_NET` |
| [`b449d6622`](https://github.com/Aetherinox/csf-firewall/commit/b449d6622) | feat(ui): add CSRF protection to web ui |
| [`902ac673d`](https://github.com/Aetherinox/csf-firewall/commit/902ac673d) | chore(cfg): update TCP and UDP port list |
| [`d44e90c72`](https://github.com/Aetherinox/csf-firewall/commit/d44e90c72) | chore(cfg): add `RustDesk` to TCP and UDP app lists |
| [`c7260bef9`](https://github.com/Aetherinox/csf-firewall/commit/c7260bef9) | Replace the outdated portknocking.org link in the port knocking docs |
| [`4eb41c5f8`](https://github.com/Aetherinox/csf-firewall/commit/4eb41c5f8) | chore(cfg): update `DYNDNS` config descriptions |
| [`76d7efeaa`](https://github.com/Aetherinox/csf-firewall/commit/76d7efeaa) | chore(cfg): update `LF_GLOBAL` and `GLOBAL_*` config descriptions |
| [`16850fcc1`](https://github.com/Aetherinox/csf-firewall/commit/16850fcc1) | chore(conf): update local and global dyndns |
| [`bb5235f48`](https://github.com/Aetherinox/csf-firewall/commit/bb5235f48) | chore(csf): update default settings and descriptions                                      |
| [`5d4d9cd6d`](https://github.com/Aetherinox/csf-firewall/commit/5d4d9cd6d) | chore(cfg): update `MESSENGER` config notes                                               |
| [`a23ffc8cf`](https://github.com/Aetherinox/csf-firewall/commit/a23ffc8cf) | feat(lfd): add option `LFD_PROCESS_BIND` to restrict PID ownership checks to parent process |
| [`a95b63d62`](https://github.com/Aetherinox/csf-firewall/commit/a95b63d62) | chore(cfg): update `LOGSCANNER` with globs warning                                        |
| [`a94ca865a`](https://github.com/Aetherinox/csf-firewall/commit/a94ca865a) | chore(cfg): update `LF_INTEGRITY` minimum threshold to 120s                               |
| [`4f680e295`](https://github.com/Aetherinox/csf-firewall/commit/4f680e295) | chore(cfg): update setting `LF_DIRWATCH`                                                  |
| [`e4e1f4237`](https://github.com/Aetherinox/csf-firewall/commit/e4e1f4237) | chore(cfg): update setting `LF_EXPLOIT`                                                   |
| [`c9336994a`](https://github.com/Aetherinox/csf-firewall/commit/c9336994a) | chore(cfg): update setting `CC_LOOKUPS`                                                   |
| [`3aabe3966`](https://github.com/Aetherinox/csf-firewall/commit/3aabe3966) | chore(cfg): update setting `CC_IGNORE`                                                    |
| [`dd5b5d777`](https://github.com/Aetherinox/csf-firewall/commit/dd5b5d777) | chore(cfg): update setting `PT_LIMIT`                                                     |
| [`d2b6358d0`](https://github.com/Aetherinox/csf-firewall/commit/d2b6358d0) | chore(cfg): separate setting `GLOBAL_*` with proper description                           |
| [`7bd25d444`](https://github.com/Aetherinox/csf-firewall/commit/7bd25d444) | chore(cfg): separate setting `LF_GLOBAL` with proper description                          |
| [`0fa1f0428`](https://github.com/Aetherinox/csf-firewall/commit/0fa1f0428) | feat(sponsor): update default value for sponsor setting `SPONSOR_ICON_ANIM`               |
| [`bd625f7f9`](https://github.com/Aetherinox/csf-firewall/commit/bd625f7f9) | feat(ui): add new setting `SPONSOR_HIDE_ICON` #72                                         |
| [`30c34c9ad`](https://github.com/Aetherinox/csf-firewall/commit/30c34c9ad) | style(generic): update formatting                                                         |
| [`4f7fb1a21`](https://github.com/Aetherinox/csf-firewall/commit/4f7fb1a21) | chore: add input value type to LF_MODSEC_PERM comments #59                                |
| [`ce875faf3`](https://github.com/Aetherinox/csf-firewall/commit/ce875faf3) | chore: update config description for `LF_MODSEC` #59                                      |
| [`e394cca24`](https://github.com/Aetherinox/csf-firewall/commit/e394cca24) | feat: add insiders config items                                                           |
| [`f01c2abcc`](https://github.com/Aetherinox/csf-firewall/commit/f01c2abcc) | feat(ui): add highlighter classes "Firewall Configuration" page                           |
| [`b47dd03a8`](https://github.com/Aetherinox/csf-firewall/commit/b47dd03a8) | feat(ui): add two settings: `UI_LOGS_REFRESH_TIME` and `UI_LOGS_START_PAUSED` #25         |
| [`a39ab335f`](https://github.com/Aetherinox/csf-firewall/commit/a39ab335f) | refactor(conf): format comments for web interface                                         |
| [`37401ee0c`](https://github.com/Aetherinox/csf-firewall/commit/37401ee0c) | feat: add content-security-policy to web interface; new settings                          |
| [`1498fa5f9`](https://github.com/Aetherinox/csf-firewall/commit/1498fa5f9) | feat: add login failure notification to login page; new setting `UI_RETRY_SHOW_REMAINING` |
| [`179ce1355`](https://github.com/Aetherinox/csf-firewall/commit/179ce1355) | chore(conf): update configs                                                               |
| [`30405bcff`](https://github.com/Aetherinox/csf-firewall/commit/30405bcff) | feat: add new `csf.conf` setting `UI_BLOCK_PRIVATE_NET`                                   |
| [`4eef2bfe3`](https://github.com/Aetherinox/csf-firewall/commit/4eef2bfe3) | feat: add env var `UI_LOGS_REFRESH`                                                       |
| [`e10d53ef3`](https://github.com/Aetherinox/csf-firewall/commit/e10d53ef3) | feat: add env var `UI_BLOCK_PRIVATE_NET`                                                  |

**New Configuration Options:**

| Setting                   | Description                   | Issue |
| ------------------------- | ----------------------------- | ----- |
| `SPONSOR_ICON_ANIM`       | Enable sponsor icon animation | -     |
| `SPONSOR_ICON_HIDE`       | Hide sponsor icon in UI (added as `SPONSOR_HIDE_ICON` in [`bd625f7f9`](https://github.com/Aetherinox/csf-firewall/commit/bd625f7f9), renamed in [`0fa1f0428`](https://github.com/Aetherinox/csf-firewall/commit/0fa1f0428)) | #72   |
| `UI_LOGS_REFRESH_TIME`    | Log refresh interval          | #25   |
| `UI_LOGS_START_PAUSED`    | Start with logs paused        | #25   |
| `UI_RETRY_SHOW_REMAINING` | Show remaining login attempts | -     |
| `UI_BLOCK_PRIVATE_NET`    | Block private network ranges  | -     |
| `UI_WEBMIN_SHOW_BUTTON_CONFIG` | Show config button in Webmin module ([`a51a077ab`](https://github.com/Aetherinox/csf-firewall/commit/a51a077ab)) | -     |
| `LFD_PROCESS_BIND`        | Restrict PID-file checks and full shutdown to the lfd parent process ([`a23ffc8cf`](https://github.com/Aetherinox/csf-firewall/commit/a23ffc8cf)) | -     |
| `UI_CSRF`                 | CSRF token required for state-changing web UI actions ([`b449d6622`](https://github.com/Aetherinox/csf-firewall/commit/b449d6622)) | -     |
| `URLGET_SSL_DISABLED`     | Allow plain HTTP for CSF update requests ([`a9a2582ea`](https://github.com/Aetherinox/csf-firewall/commit/a9a2582ea)) | -     |

The 2026-08/09 `chore(cfg)` commits only rewrite comments and descriptions
(`LF_GLOBAL`, `GLOBAL_*`, `PT_LIMIT`, `CC_IGNORE`, `CC_LOOKUPS`, `LF_EXPLOIT`,
`LF_DIRWATCH`, `LF_INTEGRITY`, `LOGSCANNER`, `MESSENGER*`); no existing default value
changed.

**Default changed:** `csf.conf` ships `DEBUG = "1"` since [`76d7efeaa`](https://github.com/Aetherinox/csf-firewall/commit/76d7efeaa) (official and the
six platform confs: `"0"`). That commit is titled as a description update, so this looks
accidental. The accepted range is now `0-5` ([`abd3f8cf8`](https://github.com/Aetherinox/csf-firewall/commit/abd3f8cf8)).

---

## Modified Files - ConfigServer Modules (24 files)

All Perl modules in `csf-firewall-aetherinox/src/ConfigServer/` directory.

### DisplayUI.pm (Web Interface)

**Commit History:**

| Commit      | Description                                                                                |
| ----------- | ------------------------------------------------------------------------------------------ |
| [`109d7a215`](https://github.com/Aetherinox/csf-firewall/commit/109d7a215) | fix(security): sanitize plain text logs for `upgrade` page |
| [`7a8df1315`](https://github.com/Aetherinox/csf-firewall/commit/7a8df1315) | fix(ui): ensure CSRF token rotates, ensure no leaks into urls |
| [`d12a41b9f`](https://github.com/Aetherinox/csf-firewall/commit/d12a41b9f) | feat(webui): add portal button to footer |
| [`1bfd43d58`](https://github.com/Aetherinox/csf-firewall/commit/1bfd43d58) | fix(display): padded spaces now properly counted to calculate indentation based on csf.conf |
| [`f5eb21f19`](https://github.com/Aetherinox/csf-firewall/commit/f5eb21f19) | refactor(display): text starting with `https` turned into href within csf web ui |
| [`e779d13e9`](https://github.com/Aetherinox/csf-firewall/commit/e779d13e9) | fix(display): force `https` / SSL on manual version update |
| [`82f37e8d0`](https://github.com/Aetherinox/csf-firewall/commit/82f37e8d0) | fix(display): harden cluster config input in web ui |
| [`2aa9166b7`](https://github.com/Aetherinox/csf-firewall/commit/2aa9166b7) | feat(ui): add confirmation dialog before automatic service shutdown |
| [`b449d6622`](https://github.com/Aetherinox/csf-firewall/commit/b449d6622) | feat(ui): add CSRF protection to web ui |
| [`248f5c80e`](https://github.com/Aetherinox/csf-firewall/commit/248f5c80e) | fix(ui): encode `Cloudflare` request params |
| [`9e089fa8d`](https://github.com/Aetherinox/csf-firewall/commit/9e089fa8d) | fix(ui): prevent false success if `csf.ignore` can't be opened |
| [`0bfbb2871`](https://github.com/Aetherinox/csf-firewall/commit/0bfbb2871) | fix(ui): preserve settings missing from config form, instead of emptying |
| [`5e71ce4ac`](https://github.com/Aetherinox/csf-firewall/commit/5e71ce4ac) | fix(ui): require valid ip or cidr for quick ignore |
| [`ed38dda4a`](https://github.com/Aetherinox/csf-firewall/commit/ed38dda4a) | fix(ui): reset the match count for each log file (`$total`) |
| [`214fe986f`](https://github.com/Aetherinox/csf-firewall/commit/214fe986f) | fix(ui): escape logs grep output |
| [`b59f6184f`](https://github.com/Aetherinox/csf-firewall/commit/b59f6184f) | fix(security): restrict web ui files allowed to be edited |
| [`c4d704ac5`](https://github.com/Aetherinox/csf-firewall/commit/c4d704ac5) | fix(security): prevent `grep` option injection in web ui |
| [`9fe71c278`](https://github.com/Aetherinox/csf-firewall/commit/9fe71c278) | fix(security): escape ver and log values in web ui |
| [`a0697f27e`](https://github.com/Aetherinox/csf-firewall/commit/a0697f27e) | fix(security): escape values in web ui output |
| [`e0d12c5bc`](https://github.com/Aetherinox/csf-firewall/commit/e0d12c5bc) | feat(webui): restore csf upgrade interface; add `UI_UPGRADE_DISABLE` |
| [`a8853b968`](https://github.com/Aetherinox/csf-firewall/commit/a8853b968) | fix(displayui): strip `\r`; prevent double spaced output in web interface |
| [`c6d7b0daa`](https://github.com/Aetherinox/csf-firewall/commit/c6d7b0daa) | fix(logs): web ui button `refresh now` not sending call to ajax |
| [`f379f0b63`](https://github.com/Aetherinox/csf-firewall/commit/f379f0b63) | Fix(#123): stray apostrophe in `<b>` tag generates invalid HTML                            |
| [`edece43f6`](https://github.com/Aetherinox/csf-firewall/commit/edece43f6) | fix(ui): harden sponsor functionality, eliminate client-side trust                         |
| [`d85665f70`](https://github.com/Aetherinox/csf-firewall/commit/d85665f70) | fix(ui): sanitize UI, use `textContent` instead of `innerHTML`                             |
| [`c95f9ae80`](https://github.com/Aetherinox/csf-firewall/commit/c95f9ae80) | chore(ui): remove external dependency                                                      |
| [`2afe04d9f`](https://github.com/Aetherinox/csf-firewall/commit/2afe04d9f) | style(ui): conformity                                                                      |
| [`1661d87e5`](https://github.com/Aetherinox/csf-firewall/commit/1661d87e5) | fix(interworx): correct vertical scrollbar showing in iframe                              |
| [`015a69e65`](https://github.com/Aetherinox/csf-firewall/commit/015a69e65) | fix(cyberpanel): correct issue with iframe showing small vertical scrollbar               |
| [`1f33294d8`](https://github.com/Aetherinox/csf-firewall/commit/1f33294d8) | fix(cyberpanel): fix footer padding for cyberpanel                                         |
| [`c73b72a1e`](https://github.com/Aetherinox/csf-firewall/commit/c73b72a1e) | feat(ui): add new class tag `value-restricted`, `value-disabled`                           |
| [`522fcc616`](https://github.com/Aetherinox/csf-firewall/commit/522fcc616) | feat(cyberpanel): enable new footer with theme selector                                    |
| [`69e172605`](https://github.com/Aetherinox/csf-firewall/commit/69e172605) | feat(cwp): enable new footer for `control web panel`                                       |
| [`54a924443`](https://github.com/Aetherinox/csf-firewall/commit/54a924443) | feat(directadmin): enable new footer for `directadmin`                                     |
| [`fd0bb6db4`](https://github.com/Aetherinox/csf-firewall/commit/fd0bb6db4) | fix(ui): force homepage buttons to have same width                                         |
| [`452ed724d`](https://github.com/Aetherinox/csf-firewall/commit/452ed724d) | fix(ui): proper formatting for each section in gui config editor                           |
| [`0fa1f0428`](https://github.com/Aetherinox/csf-firewall/commit/0fa1f0428) | feat(sponsor): update default value for sponsor setting `SPONSOR_ICON_ANIM`                |
| [`8853f98f5`](https://github.com/Aetherinox/csf-firewall/commit/8853f98f5) | fix(ui): incorrectly adding gap between first and second line in web interface             |
| [`df6dc4651`](https://github.com/Aetherinox/csf-firewall/commit/df6dc4651) | fix(webmin): add webmin `settings` button to interface without breaking theme js           |
| [`70f5a8db7`](https://github.com/Aetherinox/csf-firewall/commit/70f5a8db7) | fix(webmin): ensure each setting is properly formatted, pre-wrap descriptions              |
| [`bd625f7f9`](https://github.com/Aetherinox/csf-firewall/commit/bd625f7f9) | feat(ui): add new setting `SPONSOR_HIDE_ICON` #72                                          |
| [`aecdc1cfc`](https://github.com/Aetherinox/csf-firewall/commit/aecdc1cfc) | feat(ui): hide sponsor button if `SPONSOR_LICENSE` specified, or `UI_SPONSOR_HIDE = 1` #72 |
| [`66402705a`](https://github.com/Aetherinox/csf-firewall/commit/66402705a) | feat(ui): remove beating heart animation for sponsor icon #72                              |

**Key Changes:**

- Homepage button width consistency
- GUI config editor section formatting
- Sponsor icon animation setting
- Sponsor icon visibility controls
- New footer with theme selector for CyberPanel, CWP, DirectAdmin
- CSS class tags: `value-restricted`, `value-disabled`
- Iframe scrollbar fixes for InterWorx and CyberPanel
- Webmin settings button integration
- UI formatting fixes
- Setting description formatting
- Hardened sponsor functionality (eliminate client-side trust)
- UI sanitization (use `textContent` over `innerHTML`)
- Config editor select line: `<b'>$start</b>` corrected to `<b>$start</b>` (#123)
- CSRF protection: 64-hex token in `/var/lib/csf/ui.token` (mode 0600), 12-hour rotation with
  the previous token still accepted, constant-time compare; read-only pages need no token.
  Enabled when `UI_CSRF` is missing or empty
- Ignore and template editors restricted to fixed file lists (previously any `[\w.]` name)
- Log search passes the pattern with `grep -e`, blocking option injection
- Settings missing from a submitted config form keep their value instead of being emptied
- Cluster config: strips quotes/newlines/NUL, rejects unknown settings, blocks
  `CLUSTER_KEY`, `UI_PASS`, `UI_USER` when `RESTRICT_UI` is enabled
- "Quick Ignore" requires a valid IP/CIDR (previously accepted empty or `all`)
- CSF upgrade page works in the integrated UI by polling `/var/log/csf/csf_upgrade.log`

### DisplayResellerUI.pm

**Changes:** Reseller UI modifications paralleling DisplayUI.pm changes

### URLGet.pm (HTTP Fetch Hardening, 2026-08)

**Commit History:**

| Commit      | Description                                                                              |
| ----------- | ---------------------------------------------------------------------------------------- |
| [`cbb17beff`](https://github.com/Aetherinox/csf-firewall/commit/cbb17beff) | fix(urlget): force tls verification for LWP and wget (when enabled) |
| [`727b1c3c0`](https://github.com/Aetherinox/csf-firewall/commit/727b1c3c0) | fix(urlget): enable ssl requests |
| [`8f50b7da0`](https://github.com/Aetherinox/csf-firewall/commit/8f50b7da0) | fix(urlget): use csf setting `URLPROXY` for curl/wget |
| [`b0945f3f2`](https://github.com/Aetherinox/csf-firewall/commit/b0945f3f2) | fix(urlget): hide urls from cmd `ps`, fail on curl/wget |
| [`2ce1d6fb7`](https://github.com/Aetherinox/csf-firewall/commit/2ce1d6fb7) | fix(urlget): delete tmp file, prevent using across multiple sessions |
| [`91afc1e71`](https://github.com/Aetherinox/csf-firewall/commit/91afc1e71) | fix(urlget): integrate with package `Secrets` for redaction |
| [`155c612c7`](https://github.com/Aetherinox/csf-firewall/commit/155c612c7) | fix(urlget): preserve `$proxy` setting between requests |
| [`975fad924`](https://github.com/Aetherinox/csf-firewall/commit/975fad924) | refactor(urlget): rename URLGet method and timeout variables                             |
| [`049834e94`](https://github.com/Aetherinox/csf-firewall/commit/049834e94) | chore(urlget): limit max url length passed to urlget package                             |
| [`b0e295a28`](https://github.com/Aetherinox/csf-firewall/commit/b0e295a28) | fix(urlget): reject control chars; block crlf/nul injection                              |
| [`bfe81e5e4`](https://github.com/Aetherinox/csf-firewall/commit/bfe81e5e4) | fix(urlget): use `cmd_label` instead of hard string label for utilities                  |
| [`edb5bd01f`](https://github.com/Aetherinox/csf-firewall/commit/edb5bd01f) | fix(urlget): prevent command injection in curl/wget fallback; build argv instead of shell string |
| [`1d23805ce`](https://github.com/Aetherinox/csf-firewall/commit/1d23805ce) | fix(urlget): correct completed request logging order                                     |
| [`0ac5932f8`](https://github.com/Aetherinox/csf-firewall/commit/0ac5932f8) | fix(urlget): redact sensitive parameters from requests                                   |
| [`57b210322`](https://github.com/Aetherinox/csf-firewall/commit/57b210322) | fix(urlget): remove duplicate request                                                    |

**Key Changes:**

- curl/wget fallback (`_method_curlwget`) now runs an argv list through `open3`
  instead of a `/bin/sh` command string, which removes shell command injection
- `urlget()` rejects control characters (CR/LF/NUL), non-`http(s)://` schemes and
  URLs longer than 2,048 characters (`$GET_URL_LEN_MAX`)
- New `_url_sanitize()` redacts `key`, `license`, `token`, `password` and similar
  query values in debug logs and returned error strings
- Every `urlget()` call previously issued the request twice; the duplicate is removed
- Timeouts moved into `$GET_TIMEOUT_CONNECT` (300s) and `$GET_TIMEOUT_ALARM` (600s);
  HTTP::Tiny alarm drops from 1200s to 600s, LWP alarm rises from 300s to 600s and the
  LWP client timeout from 30s to 300s
- TLS certificates verified for all methods since 16.02: HTTP::Tiny `verify_SSL => 1`,
  LWP `verify_hostname => 1`, wget `--check-certificate`, curl without `-k`
  (official uses `curl -k`)
- URLs are passed to curl/wget on stdin (`-K -`, `-i -`), so they no longer show in `ps`
- `_url_sanitize()` replaced by `ConfigServer::Secrets`. The raw `$err` in the
  `_with_alarm_timeout` debug line is now redacted by `Logger::logfile()`
- Plain `http://` URLs are still accepted (`^https?://`)

### Messenger.pm (2026-08 to 2026-11)

**Commit History:**

| Commit      | Description                                                                              |
| ----------- | ---------------------------------------------------------------------------------------- |
| [`4f3389e49`](https://github.com/Aetherinox/csf-firewall/commit/4f3389e49) | feat(messenger): limit repeated listener restarts |
| [`19be2fa74`](https://github.com/Aetherinox/csf-firewall/commit/19be2fa74) | refactor(messenger): modernize sub `Messenger::start` |
| [`2bf6d2344`](https://github.com/Aetherinox/csf-firewall/commit/2bf6d2344) | refactor(messenger): modernize initialization |
| [`d7af18ee5`](https://github.com/Aetherinox/csf-firewall/commit/d7af18ee5) | feat(messenger): security refactor |
| [`063567894`](https://github.com/Aetherinox/csf-firewall/commit/063567894) | fix(messenger): handle reCAPTCHA unblock file write failures |
| [`b311fbc0c`](https://github.com/Aetherinox/csf-firewall/commit/b311fbc0c) | fix: update callers for renamed `GetIPs` and `Sanity` deprecated subs |
| [`8464e0081`](https://github.com/Aetherinox/csf-firewall/commit/8464e0081) | chore: push pending commits (Messenger.pm reformat, extra debug logging)                 |
| [`0b9509a82`](https://github.com/Aetherinox/csf-firewall/commit/0b9509a82) | chore(messenger): define packages                                                        |
| [`33682f541`](https://github.com/Aetherinox/csf-firewall/commit/33682f541) | fix(messenger): original code parentheses bug                                            |
| [`7946ea17e`](https://github.com/Aetherinox/csf-firewall/commit/7946ea17e) | refactor(messenger): housekeeping                                                        |
| [`f13f3aa96`](https://github.com/Aetherinox/csf-firewall/commit/f13f3aa96) | fix(messenger): write recaptcha.php with `0600` permissions                              |
| [`f9168fa9e`](https://github.com/Aetherinox/csf-firewall/commit/f9168fa9e) | fix(messenger): prevent running with root uid/gid                                        |

**Key Changes:**

- `messenger()`, `messengerv2()` and `messengerv3()` all refuse to run when
  `MESSENGER_USER` resolves to uid/gid 0 or is invalid (official v2/v3 had no check)
- `recaptcha.php` (holds the reCAPTCHA secret) is written with mode `600` instead of `644`
- `scalar(keys %sslcerts < 1)` rewritten as `!keys %sslcerts` in v1 (equivalent in Perl, since
  `keys` binds tighter than `<`; v2/v3 keep the old form); the error now names
  `MESSENGER_HTTPS_CONF`
- Added `PACKAGE_NAME` / `SUB_MESSENGER_V*` constants and `DEBUG`-gated logging
- Messenger v1 calls `Aegis::initialize()` to drop to `MESSENGER_USER` and refuses to start if
  that fails; workers close file descriptors that are not on an allowlist
- After the privilege drop, logs go to `/var/log/lfd_messenger.log`

### CheckIP.pm

**Commit History:**

| Commit      | Description                                                                              |
| ----------- | ---------------------------------------------------------------------------------------- |
| [`515f58181`](https://github.com/Aetherinox/csf-firewall/commit/515f58181) | fix(checkip): avoid creating expensive Net::IP objects in addr_parse (ref #153) |
| [`64e3b91ed`](https://github.com/Aetherinox/csf-firewall/commit/64e3b91ed) | fix(checkip): operator precedence in `addr_parse()`; binip length ignored |
| [`48627e673`](https://github.com/Aetherinox/csf-firewall/commit/48627e673) | fix(checkip): accept plain text IPs and CIDRs without addr_parse() |
| [`01c7aad20`](https://github.com/Aetherinox/csf-firewall/commit/01c7aad20) | feat(checkip): expand IP parsing, conversion, and validation |
| [`378f639f1`](https://github.com/Aetherinox/csf-firewall/commit/378f639f1) | feat: add updated checkip module                                                         |
| [`03e635d44`](https://github.com/Aetherinox/csf-firewall/commit/03e635d44) | fix(checkip): reject IPv4 and IPv6 /0 CIDR prefixes                                      |

**Key Changes:**

- `checkip()` / `cccheckip()` used `if ($cidr)`, so a `/0` prefix (string `"0"` is
  false in Perl) skipped the range check and was accepted; now `/0` is rejected for
  IPv4 and IPv6
- IPv6 loopback test changed from numeric `$ip == 1` to string `$ip eq "1"`, so stripped
  addresses that merely start with `1` are no longer treated as loopback
- Module reformatted, `$VERSION` 1.03 → 15.11, new non-exported `tests_checkip()`
  self-test helper; exported API (`checkip`, `cccheckip`) unchanged
- New `addr_*` helpers parse text, binary, hex and integer addresses; `addr_parse()` no longer
  uses `Net::IP`/`Math::BigInt` (#153), and large zone lists use a fast path (PR #127)

### Logger.pm, Config.pm, GetIPs.pm, Sendmail.pm (2026-08 to 2026-09)

**Commit History:**

| Commit      | Description                                                                              |
| ----------- | ---------------------------------------------------------------------------------------- |
| [`2c6192684`](https://github.com/Aetherinox/csf-firewall/commit/2c6192684) | fix(logger): detect globally executed code not specifically in subroutine                |
| [`88b12088e`](https://github.com/Aetherinox/csf-firewall/commit/88b12088e) | feat(logger): add calling sub name                                                       |
| [`389ec3588`](https://github.com/Aetherinox/csf-firewall/commit/389ec3588) | chore(sendmail): full sendmail message migrated to `DEBUG:2`                             |
| [`beac44664`](https://github.com/Aetherinox/csf-firewall/commit/beac44664) | chore: housekeeping (`Config.pm` `$VERSION` 15.11, comment fixes)                        |
| [`822c39413`](https://github.com/Aetherinox/csf-firewall/commit/822c39413) | style(config): update whitespace formatting                                              |
| [`3c061d50f`](https://github.com/Aetherinox/csf-firewall/commit/3c061d50f) | feat(config): add sub `getsingle`                                                        |
| [`b3f100e22`](https://github.com/Aetherinox/csf-firewall/commit/b3f100e22) | refactor(logger): modernize logging, add lazy config loading                             |
| [`560c20ba5`](https://github.com/Aetherinox/csf-firewall/commit/560c20ba5) | feat(logger): add leveled debug logging helper                                           |
| [`371ff5eea`](https://github.com/Aetherinox/csf-firewall/commit/371ff5eea) | chore(getips): re-write module                                                           |
| [`5390afc2d`](https://github.com/Aetherinox/csf-firewall/commit/5390afc2d) | chore: import `ConfigServer::Logger` in module `Sendmail`                                |

**Key Changes:**

- `Logger::logfile()` rewritten: forms `logfile(message)`, `logfile(status, message)` and
  `logfile(type, status, message)` with types `normal`, `root`, `all`, `DEBUG:0`-`DEBUG:5`;
  named or numeric status (FAIL/OK/WARN/ABORT/INFO), a separate root log `lfd-root.log`,
  caller tag `file:line->sub()`, lazy config/syslog loading, and a result hashref for
  written or suppressed lines (was `undef`)
- `logfile()` gates `DEBUG:1`-`DEBUG:5` lines against `csf.conf` `DEBUG` (official
  `lfd.pl` already compared `DEBUG >= n`); the full failed Sendmail message is now
  logged only at `DEBUG >= 2`
- New `ConfigServer::Config->getsingle($item)` reads one `csf.conf` key without
  running `loadconfig()` validation (used by `CheckIP.pm`)
- `GetIPs.pm` rewritten: `getips()` renamed to `resolve()`, `hex2ip`/`ip2hex`/`ipv4in6`
  moved in, Exporter removed (see Known Issues under Detailed Change Analysis)

### ServerCheck.pm (Redesign, 2026-12)

**Commit History:**

| Commit      | Description |
| ----------- | ----------- |
| [`89ea21887`](https://github.com/Aetherinox/csf-firewall/commit/89ea21887) | fix(servercheck): reported incorrect deprecated ciphers for TLS1.1/1.2 |
| [`fa28540c3`](https://github.com/Aetherinox/csf-firewall/commit/fa28540c3) | chore(servercheck): add additional `optional` services |
| [`eefe307ba`](https://github.com/Aetherinox/csf-firewall/commit/eefe307ba) | feat(servercheck): add new test for csf setting `UI_CSRF` |
| [`895f41b10`](https://github.com/Aetherinox/csf-firewall/commit/895f41b10) | fix(servercheck): properly identify servers running `cPanel` |
| [`60bfb7346`](https://github.com/Aetherinox/csf-firewall/commit/60bfb7346) | feat(ui): redesign `servercheck` security checks and reporting |
| [`05a489e8c`](https://github.com/Aetherinox/csf-firewall/commit/05a489e8c) | fix(servercheck): remove duplicate subroutine `servicescheck`, replaced with newer version |
| [`0e141c0a6`](https://github.com/Aetherinox/csf-firewall/commit/0e141c0a6) | refactor(servercheck): remove tests for discontinued product `cPAddons` |
| [`550ea0776`](https://github.com/Aetherinox/csf-firewall/commit/550ea0776) | fix(servercheck): detect php 8.6 `php -i` output |
| [`b311fbc0c`](https://github.com/Aetherinox/csf-firewall/commit/b311fbc0c) | fix: update callers for renamed `GetIPs` and `Sanity` deprecated subs |
| [`fec1743e3`](https://github.com/Aetherinox/csf-firewall/commit/fec1743e3) | fix(servercheck): sub `report` truncated |

**Key Changes:**

- Compiles again: truncated `sub report` restored, broken `getips`/`sanity` imports fixed
- Redesigned report and scoring, 30+ new tests (per the commit message), Nginx checks and a
  package end-of-life map
- Flags TLS 1.1, SSLv3, PHP <= 8.1, Perl <= 5.38, Apache <= 2.2 and Nginx <= 1.29
- Discontinued cPAddons tests removed; PHP 8.6 `php -i` output supported

### CloudFlare.pm, RegexMain.pm, KillSSH.pm, GetEthDev.pm (2026-12)

**Commit History:**

| Commit      | Description |
| ----------- | ----------- |
| [`4bd51a440`](https://github.com/Aetherinox/csf-firewall/commit/4bd51a440) | feat(cloudflare): detect missing https dependency |
| [`facf9a4e8`](https://github.com/Aetherinox/csf-firewall/commit/facf9a4e8) | feat(cloudflare): Add token validation, informative log output |
| [`6dfe7d80f`](https://github.com/Aetherinox/csf-firewall/commit/6dfe7d80f) | fix(cloudflare): failed requests logged an empty message (ref #154) |
| [`7c4f675c5`](https://github.com/Aetherinox/csf-firewall/commit/7c4f675c5) | fix(cloudflare): automatic blocks never sent to CF (ref #154) |
| [`a8c58e819`](https://github.com/Aetherinox/csf-firewall/commit/a8c58e819) | fix(regex): smtp auth parsing for additional exim log formats (ref #148) |
| [`08472a3cf`](https://github.com/Aetherinox/csf-firewall/commit/08472a3cf) | fix(security): prevent lfd from blocking wrong login ip |
| [`9441f5577`](https://github.com/Aetherinox/csf-firewall/commit/9441f5577) | fix(regex): match Dovecot `Inactivity during authentication` |
| [`e79e99ff6`](https://github.com/Aetherinox/csf-firewall/commit/e79e99ff6) | fix(killssh): blocking a clients ip did not kill the current active session |
| [`b58b54374`](https://github.com/Aetherinox/csf-firewall/commit/b58b54374) | fix(getethdev): prevent stale interface scan results |
| [`3cf64b1ce`](https://github.com/Aetherinox/csf-firewall/commit/3cf64b1ce) | fix(getethdev): a binary without exec bit can cause lfd to crash |

**Key Changes:**

- `CloudFlare.pm`: lfd passes space-separated domains but the module split only on commas, so
  automatic blocks were never sent to Cloudflare (#154); now splits on both and falls back
  to the parent domain. The official module has the same comma-only split
- `RegexMain.pm`: SSH failures take the address from the end of the log line
  (`sshd_split_source()`), so a username such as `x from 8.8.8.8 port 22` cannot get another IP
  blocked. Also matches Dovecot "Inactivity during authentication" and Exim lines with `Ci=`
- `KillSSH.pm`: blocking an IP now ends its active SSH session
- `GetEthDev.pm`: a configured binary without the exec bit no longer crashes lfd

### AbuseIP.pm

**Commit History:**

| Commit      | Description                                                                  |
| ----------- | ---------------------------------------------------------------------------- |
| [`2fce6ccb6`](https://github.com/Aetherinox/csf-firewall/commit/2fce6ccb6) | chore: update csf main repo for `v15.01` server changes                      |
| [`a6a6f93a1`](https://github.com/Aetherinox/csf-firewall/commit/a6a6f93a1) | refactor: update headers, commenting in config files, line length conformity |

**Changes:** Header updates, code formatting

### Other Modified Modules

| Module           | Primary Changes               |
| ---------------- | ----------------------------- |
| `CheckIP.pm`     | See CheckIP.pm section above  |
| `CloudFlare.pm`  | See CloudFlare.pm section above |
| `Config.pm`      | Config parsing; `getsingle()` (see Logger.pm section) |
| `GetEthDev.pm`   | See CloudFlare.pm section above |
| `GetIPs.pm`      | Rewritten (see Logger.pm section, Known Issues) |
| `KillSSH.pm`     | See CloudFlare.pm section above |
| `Logger.pm`      | See Logger.pm section above   |
| `LookUpIP.pm`    | IP lookup functionality       |
| `Messenger.pm`   | See Messenger.pm section above |
| `Ports.pm`       | Port management               |
| `RBLCheck.pm`    | RBL checking                  |
| `RBLLookup.pm`   | RBL lookup                    |
| `RegexMain.pm`   | See CloudFlare.pm section above |
| `Sanity.pm`      | System validation             |
| `Sendmail.pm`    | Failed-message logging moved to `DEBUG:2` |
| `ServerCheck.pm` | See ServerCheck.pm section above |
| `ServerStats.pm` | Statistics collection         |
| `Service.pm`     | Service management            |
| `Slurp.pm`       | File reading                  |
| `URLGet.pm`      | See URLGet.pm section above   |
| `cseUI.pm`       | CSE UI components             |

---

## Modified Files - Configuration Files

### Platform-Specific Configurations

All platform configs have been modified with formatting updates and new options:

| File                   | Platform          |
| ---------------------- | ----------------- |
| `csf.cwp.conf`         | Control Web Panel |
| `csf.cyberpanel.conf`  | CyberPanel        |
| `csf.directadmin.conf` | DirectAdmin       |
| `csf.generic.conf`     | Generic Linux     |
| `csf.interworx.conf`   | InterWorx         |
| `csf.vesta.conf`       | VestaCP           |

**Key-level differences vs official platform configs:**

| Change | Files | Commit |
| ------ | ----- | ------ |
| `LFD_PROCESS_BIND = "0"` added | all 7 `csf*.conf` | [`a23ffc8cf`](https://github.com/Aetherinox/csf-firewall/commit/a23ffc8cf) |
| `UI_CSRF = "1"` added | all 7 `csf*.conf` | [`b449d6622`](https://github.com/Aetherinox/csf-firewall/commit/b449d6622) |
| `URLGET_SSL_DISABLED = "0"` added | all 7 `csf*.conf` | [`a9a2582ea`](https://github.com/Aetherinox/csf-firewall/commit/a9a2582ea) |
| `DEBUG` default `"0"` → `"1"` | `csf.conf` only | [`76d7efeaa`](https://github.com/Aetherinox/csf-firewall/commit/76d7efeaa) |
| `MESSENGERV2 = "0"` uncommented (official ships it as `#MESSENGERV2 = "0"`) | 6 platform confs (already active in `csf.conf`) | [`bb5235f48`](https://github.com/Aetherinox/csf-firewall/commit/bb5235f48) |
| `LF_APACHE_401_PERM` line dropped during a comment reformat | `csf.cwp.conf`, `csf.cyberpanel.conf`, `csf.interworx.conf` | [`353bfe2c0`](https://github.com/Aetherinox/csf-firewall/commit/353bfe2c0) |
| `LF_APACHE_401_PERM` line dropped during a comment reformat | `csf.vesta.conf` | [`b3a24e6fd`](https://github.com/Aetherinox/csf-firewall/commit/b3a24e6fd) |
| `LF_APACHE_404_PERM` line dropped during a comment reformat | `csf.generic.conf` | [`353bfe2c0`](https://github.com/Aetherinox/csf-firewall/commit/353bfe2c0) |
| `RT_POPRELAY_ALERT` / `_LIMIT` / `_BLOCK` present (absent from official) | `csf.directadmin.conf` | [`43a2a7d6e`](https://github.com/Aetherinox/csf-firewall/commit/43a2a7d6e) |

The dropped `LF_APACHE_40x_PERM` keys are still read by `lfd.pl` (`disable401`/`disable404`).
`defaults.txt` lists both at `3600`, but nothing merges it into the loaded config
(`getdefault()` is only used for display text in `ServerCheck.pm`), so on these platforms the key is undefined, `lfd.pl`
sets `$perm = 1`, and `LF_APACHE_401`/`LF_APACHE_404` blocks become permanent instead of
3600-second temporary blocks. Impact is limited to admins who enable those features
(both default to `"0"`). Both removals landed on 2025-10-07 in config-reformat commits
(`353bfe2c0` is titled "chore(ssl): update ssl cert and key for web interface"), so they
look accidental.

### Allow and Ignore Lists

| File            | Purpose                 |
| --------------- | ----------------------- |
| `csf.allow`     | IP allowlist            |
| `csf.deny`      | IP denylist             |
| `csf.ignore`    | Process ignore patterns |
| `csf.pignore`   | Port ignore patterns    |
| `csf.fignore`   | File ignore patterns    |
| `csf.rignore`   | Regex ignore patterns   |
| `csf.mignore`   | Mail ignore patterns    |
| `csf.suignore`  | SU ignore patterns      |
| `csf.logignore` | Log ignore patterns     |
| `csf.uidignore` | UID ignore patterns     |
| `csf.signore`   | Script ignore patterns  |

### Other Configuration Files

| File              | Purpose              | Changes                  |
| ----------------- | -------------------- | ------------------------ |
| `csf.blocklists`  | IP blocklist sources | Added AbuseIPDB template; CIARMY URL now `https://cinsscore.com` |
| `csf.cloudflare`  | Cloudflare account rules | Header rewritten with setup instructions |
| `csf.rblconf`     | RBL configuration    | Updated servers          |
| `csf.logfiles`    | Log file locations   | Updated paths            |
| `csf.syslogs`     | Syslog configuration | Updated settings         |
| `csf.syslogusers` | Syslog users         | Updated users            |
| `csf.dirwatch`    | Directory watch      | Updated paths            |
| `csf.dyndns`      | Dynamic DNS          | Updated settings         |
| `csf.redirect`    | Port redirects       | Updated rules            |
| `csf.resellers`   | Reseller config      | Updated settings         |
| `csf.sips`        | Server IPs           | Updated IPs              |
| `csf.smtpauth`    | SMTP auth            | Updated settings         |

---

## Modified Files - Platform Integrations

### cPanel Integration

| File                                    | Changes                |
| --------------------------------------- | ---------------------- |
| `cpanel/csf.cgi`                        | CGI interface updates  |
| `cpanel/Driver/ConfigServercsf/META.pm` | Driver metadata        |
| `cpanel.allow`                          | cPanel allowlist       |
| `cpanel.ignore`                         | cPanel ignore patterns |
| `cpanel.comodo.allow`                   | Comodo integration     |
| `cpanel.comodo.ignore`                  | Comodo ignore patterns |

### DirectAdmin Integration

| File                | Changes                      |
| ------------------- | ---------------------------- |
| `da/` directory     | Updated images and interface |
| `csf.directadmin.*` | DirectAdmin-specific configs |

### Control Web Panel Integration

| File             | Changes              |
| ---------------- | -------------------- |
| `cwp/` directory | CWP interface        |
| `csf.cwp.*`      | CWP-specific configs |

Commit [`ea9c86b60`](https://github.com/Aetherinox/csf-firewall/commit/ea9c86b60): Changed branding from "CentOS Web Panel" to "Control Web Panel"

### CyberPanel Integration

| File                    | Changes                     |
| ----------------------- | --------------------------- |
| `cyberpanel/` directory | Python Django modules       |
| `csf.cyberpanel.*`      | CyberPanel-specific configs |

### InterWorx Integration

| File                   | Changes                    |
| ---------------------- | -------------------------- |
| `interworx/` directory | InterWorx interface        |
| `csf.interworx.*`      | InterWorx-specific configs |

### VestaCP Integration

| File                 | Changes                  |
| -------------------- | ------------------------ |
| `vestacp/` directory | VestaCP interface        |
| `csf.vesta.*`        | VestaCP-specific configs |

### Webmin Integration

| File                             | Changes       |
| -------------------------------- | ------------- |
| `webmin/csf/` directory          | Webmin module |
| New settings button              | [`df6dc4651`](https://github.com/Aetherinox/csf-firewall/commit/df6dc4651)   |
| AlmaLinux/Rocky10/RedHat support | [`036eccb34`](https://github.com/Aetherinox/csf-firewall/commit/036eccb34)   |

### Generic UI

| File              | Changes                    |
| ----------------- | -------------------------- |
| `ui/` directory   | Standalone HTTPS interface |
| Theme selector    | Dark & light themes        |
| SSL expired certs | Testing certificates       |

---

## Modified Files - Other Scripts

### Perl Scripts

| File                  | Changes                    |
| --------------------- | -------------------------- |
| `auto.pl`             | Auto-configuration updates |
| `auto.cwp.pl`         | CWP auto-config            |
| `auto.cyberpanel.pl`  | CyberPanel auto-config     |
| `auto.directadmin.pl` | DirectAdmin auto-config    |
| `auto.generic.pl`     | Generic auto-config        |
| `auto.interworx.pl`   | InterWorx auto-config      |
| `auto.vesta.pl`       | VestaCP auto-config        |
| `apf_stub.pl`         | APF compatibility stub     |

### Shell and C Files

| File                        | Changes                                              |
| --------------------------- | ---------------------------------------------------- |
| `csf.sh`                    | Main shell wrapper                                   |
| `csf.c`                     | C language component                                 |
| `extras/scripts/docker.sh`  | Docker integration script rewrite (+1692/-960 lines) |
| `extras/scripts/openvpn.sh` | OpenVPN integration script rewrite                   |
| `global.sh`                 | POSIX compliancy refactoring (+102/-441 lines)       |
| `csfpre.sh`                 | POSIX compliancy refactoring                         |
| `csfpost.sh`                | POSIX compliancy refactoring                         |
| `install.*.sh` (7 files)    | Also copy `messenger/*.html` on install/update ([`d82b1fc68`](https://github.com/Aetherinox/csf-firewall/commit/d82b1fc68)) |
| `global.sh` + `install.*.sh` | Shared installer code from the 7 panel scripts moved into `global.sh` ([`7c2c67ce2`](https://github.com/Aetherinox/csf-firewall/commit/7c2c67ce2), [`24c869998`](https://github.com/Aetherinox/csf-firewall/commit/24c869998), [`b6e403b8c`](https://github.com/Aetherinox/csf-firewall/commit/b6e403b8c)); install stops if systemd units fail to copy ([`0682bcab9`](https://github.com/Aetherinox/csf-firewall/commit/0682bcab9)) |
| `extras/scripts/docker.sh` | Opt-in `--flush-accept` sets ACCEPT policies before flushing, avoiding an SSH lockout ([`1f2d5e0d9`](https://github.com/Aetherinox/csf-firewall/commit/1f2d5e0d9)) |

### Apache, Logrotate and Bundled Crypt Files

These five files matched official CSF until late 2026:

| File | Changes | Commits |
| ---- | ------- | ------- |
| `apache.https.txt` | `ScriptAlias /local-bin /usr/bin` removed (CVE-2026-67402); `AllowOverride None`, document root only, `UserDir disabled` | [`e29d680fd`](https://github.com/Aetherinox/csf-firewall/commit/e29d680fd) |
| `apache.http.txt` | Same directory restrictions (never had the `ScriptAlias`) | [`e29d680fd`](https://github.com/Aetherinox/csf-firewall/commit/e29d680fd) |
| `lfd.logrotate` | Added a `/var/log/csf/lfd_messenger.log` stanza | [`623dd7da4`](https://github.com/Aetherinox/csf-firewall/commit/623dd7da4), [`c7de9b22b`](https://github.com/Aetherinox/csf-firewall/commit/c7de9b22b) |
| `Crypt/Blowfish_PP.pm`, `Crypt/CBC.pm` | Whitespace and line endings only | [`c7de9b22b`](https://github.com/Aetherinox/csf-firewall/commit/c7de9b22b) |

### Messenger Web Files

These three files matched official CSF through `da3f5c13e` (2026-06-16) and diverged
in September 2026:

| File | Changes | Commits |
| ---- | ------- | ------- |
| `messenger/index.php` | `HTTP_ACCEPT_LANGUAGE` lowercased and whitelisted to `^[a-z]{2}$`; language and `recaptcha.php` loaded via `dirname(__DIR__)` with `is_file()` checks | [`1e7f9ada3`](https://github.com/Aetherinox/csf-firewall/commit/1e7f9ada3) |
| `messenger/index.html` | Logo swapped from PNG to SVG data URI (also in `index.php` and `index.recaptcha.php`) | [`1e7f9ada3`](https://github.com/Aetherinox/csf-firewall/commit/1e7f9ada3) |
| `messenger/index.recaptcha.php` | cURL connect/total timeouts; JSON response validation (`success`, `hostname`); `htmlspecialchars()` on reflected `REQUEST_URI` and hostnames (reflected XSS fix); unblock-file write checked and logged (the page still shows success if the write fails); error logging | [`904d9a65f`](https://github.com/Aetherinox/csf-firewall/commit/904d9a65f), [`568f9a309`](https://github.com/Aetherinox/csf-firewall/commit/568f9a309) |

### Documentation

| File            | Changes                                                                                                    |
| --------------- | ---------------------------------------------------------------------------------------------------------- |
| `changelog.txt` | Updated changelog; 15.09 release notes added ([`7e8ee2f3f`](https://github.com/Aetherinox/csf-firewall/commit/7e8ee2f3f)) |
| `csf.1.txt`     | Man page updates                                                                                           |
| `csf.help`      | Help text updates                                                                                          |

---

## Feature Summary by Category

### New CLI Commands

| Command        | Short | Description               | Issue |
| -------------- | ----- | ------------------------- | ----- |
| `--listports`  | `-lp` | List configured ports     | #57   |
| `--addport`    | `-ap` | Add port to firewall      | #57   |
| `--removeport` | `-rp` | Remove port from firewall | #57   |

### UI Enhancements

| Feature                     | Description                            | Issue |
| --------------------------- | -------------------------------------- | ----- |
| Theme selector              | Dark & light theme support             | -     |
| CyberPanel footer           | New footer with theme selector         | -     |
| CWP footer                  | New footer for Control Web Panel       | -     |
| DirectAdmin footer          | New footer for DirectAdmin             | -     |
| CSS class tags              | `value-restricted`, `value-disabled`   | -     |
| Sponsor icon controls       | Hide/show sponsor icon                 | #72   |
| Log refresh settings        | Configurable refresh time              | #25   |
| Login attempt display       | Show remaining login attempts          | -     |
| Settings button (Webmin)    | Quick access to settings               | -     |

### Security Features

| Feature                      | Description                                              |
| ---------------------------- | -------------------------------------------------------- |
| Default credential warning   | Warning when using default web UI credentials            |
| Content-Security-Policy      | CSP headers for web interface                            |
| Private network blocking     | Option to block private network ranges                   |
| Sponsor hardening            | Eliminate client-side trust in sponsor functionality     |
| UI sanitization              | Use `textContent` instead of `innerHTML` to prevent XSS  |
| URLGet command injection fix | curl/wget fallback runs an argv list, not a shell string ([`edb5bd01f`](https://github.com/Aetherinox/csf-firewall/commit/edb5bd01f)) |
| URLGet input validation      | Reject control chars, non-HTTP(S) schemes, URLs > 2,048 chars ([`b0e295a28`](https://github.com/Aetherinox/csf-firewall/commit/b0e295a28), [`049834e94`](https://github.com/Aetherinox/csf-firewall/commit/049834e94)) |
| URLGet secret redaction      | License/API key/token values redacted from logs and errors ([`0ac5932f8`](https://github.com/Aetherinox/csf-firewall/commit/0ac5932f8)) |
| Messenger privilege check    | Refuse to run Messenger v1/v2/v3 as uid/gid 0 ([`f9168fa9e`](https://github.com/Aetherinox/csf-firewall/commit/f9168fa9e)) |
| reCAPTCHA secret permissions | `recaptcha.php` written `0600` instead of `0644` ([`f13f3aa96`](https://github.com/Aetherinox/csf-firewall/commit/f13f3aa96)) |
| reCAPTCHA page hardening     | Escape reflected `REQUEST_URI`/hostnames, validate Google response ([`904d9a65f`](https://github.com/Aetherinox/csf-firewall/commit/904d9a65f)) |
| Messenger language whitelist | `index.php` accepts only `^[a-z]{2}$` language codes ([`1e7f9ada3`](https://github.com/Aetherinox/csf-firewall/commit/1e7f9ada3)) |
| `/0` CIDR rejection          | `checkip()`/`cccheckip()` reject IPv4/IPv6 `/0` prefixes ([`03e635d44`](https://github.com/Aetherinox/csf-firewall/commit/03e635d44)) |
| CVE-2026-65638 fix | URL shell injection in the curl/wget fallback; first released in 16.00 ([`edb5bd01f`](https://github.com/Aetherinox/csf-firewall/commit/edb5bd01f)) |
| CVE-2026-65639 fix | Shell injection through advanced allow/deny rules; first released in 16.00 ([`1d1bdb41d`](https://github.com/Aetherinox/csf-firewall/commit/1d1bdb41d), [`36f964e60`](https://github.com/Aetherinox/csf-firewall/commit/36f964e60)) |
| CVE-2026-67402 fix | `/usr/bin` exposed as CGI by Messenger v3 HTTPS; first released in 16.00 ([`e29d680fd`](https://github.com/Aetherinox/csf-firewall/commit/e29d680fd)) |
| Web UI CSRF tokens | `UI_CSRF`, on by default ([`b449d6622`](https://github.com/Aetherinox/csf-firewall/commit/b449d6622), [`7a8df1315`](https://github.com/Aetherinox/csf-firewall/commit/7a8df1315)) |
| Web UI file and input limits | Editable-file lists, `grep -e`, cluster config checks ([`b59f6184f`](https://github.com/Aetherinox/csf-firewall/commit/b59f6184f), [`c4d704ac5`](https://github.com/Aetherinox/csf-firewall/commit/c4d704ac5), [`82f37e8d0`](https://github.com/Aetherinox/csf-firewall/commit/82f37e8d0)) |
| TLS verification | URLGet and `csget.pl` verify certificates ([`cbb17beff`](https://github.com/Aetherinox/csf-firewall/commit/cbb17beff), [`890c43034`](https://github.com/Aetherinox/csf-firewall/commit/890c43034)) |
| SSH log spoofing fix | Attacker-chosen usernames cannot get another IP blocked ([`08472a3cf`](https://github.com/Aetherinox/csf-firewall/commit/08472a3cf)) |
| Messenger lockdown | `Aegis.pm` privilege and file-descriptor limits ([`d7af18ee5`](https://github.com/Aetherinox/csf-firewall/commit/d7af18ee5)) |
| Log redaction | `Logger` redacts secrets through `Secrets.pm` ([`51d5f7806`](https://github.com/Aetherinox/csf-firewall/commit/51d5f7806)) |

### Bug Fixes

| Fix                                      | Commit      |
| ---------------------------------------- | ----------- |
| InterWorx iframe vertical scrollbar      | [`1661d87e5`](https://github.com/Aetherinox/csf-firewall/commit/1661d87e5) |
| CyberPanel iframe vertical scrollbar     | [`015a69e65`](https://github.com/Aetherinox/csf-firewall/commit/015a69e65) |
| CyberPanel footer padding                | [`1f33294d8`](https://github.com/Aetherinox/csf-firewall/commit/1f33294d8) |
| Homepage buttons same width              | [`fd0bb6db4`](https://github.com/Aetherinox/csf-firewall/commit/fd0bb6db4) |
| GUI config editor formatting             | [`452ed724d`](https://github.com/Aetherinox/csf-firewall/commit/452ed724d) |
| TTY detection for clean CLI output       | [`77df09930`](https://github.com/Aetherinox/csf-firewall/commit/77df09930) |
| Color code sanitization for CWP          | [`1037e4d8a`](https://github.com/Aetherinox/csf-firewall/commit/1037e4d8a) |
| UI gap in Firewall Configuration         | [`8853f98f5`](https://github.com/Aetherinox/csf-firewall/commit/8853f98f5) |
| Webmin settings button JS                | [`df6dc4651`](https://github.com/Aetherinox/csf-firewall/commit/df6dc4651) |
| DirectAdmin install error                | [`e8254d031`](https://github.com/Aetherinox/csf-firewall/commit/e8254d031) |
| lfd startup syntax (missing semicolons)  | [`c57aa3a2f`](https://github.com/Aetherinox/csf-firewall/commit/c57aa3a2f) |
| URLGet duplicate request per call        | [`57b210322`](https://github.com/Aetherinox/csf-firewall/commit/57b210322) |
| URLGet completed-request log order       | [`1d23805ce`](https://github.com/Aetherinox/csf-firewall/commit/1d23805ce) |
| Invalid `<b'>` HTML in config editor (#123) | [`f379f0b63`](https://github.com/Aetherinox/csf-firewall/commit/f379f0b63) |
| `ServerCheck.pm` compile failure         | [`fec1743e3`](https://github.com/Aetherinox/csf-firewall/commit/fec1743e3) |
| `getips` / `sanity` undefined subroutine | [`b311fbc0c`](https://github.com/Aetherinox/csf-firewall/commit/b311fbc0c) |
| `Packages::getcommand` undefined (#150)  | [`058b7d2ca`](https://github.com/Aetherinox/csf-firewall/commit/058b7d2ca) |
| Cloudflare automatic blocks never sent (#154) | [`7c4f675c5`](https://github.com/Aetherinox/csf-firewall/commit/7c4f675c5) |
| Blocking an IP did not end its SSH session | [`e79e99ff6`](https://github.com/Aetherinox/csf-firewall/commit/e79e99ff6) |
| Hourly `CC_*` ipset refill (PR #127)     | [`74ca7bbd3`](https://github.com/Aetherinox/csf-firewall/commit/74ca7bbd3) |
| "Refresh Now" log button                 | [`c6d7b0daa`](https://github.com/Aetherinox/csf-firewall/commit/c6d7b0daa) |

### New Integrations

| Integration                  | Description              | Commit      |
| ---------------------------- | ------------------------ | ----------- |
| AbuseIPDB blocklist template | IP blocklist integration | [`f2a2e5206`](https://github.com/Aetherinox/csf-firewall/commit/f2a2e5206) |
| AlmaLinux support (Webmin)   | OS support               | [`036eccb34`](https://github.com/Aetherinox/csf-firewall/commit/036eccb34) |
| Rocky Linux 10 support       | OS support               | [`036eccb34`](https://github.com/Aetherinox/csf-firewall/commit/036eccb34) |
| RedHat support (Webmin)      | OS support               | [`036eccb34`](https://github.com/Aetherinox/csf-firewall/commit/036eccb34) |

---

## Detailed Change Analysis

This section provides code-level analysis of key changes derived from commit examination.

### Port Management Commands (Issue #57)

Three new CLI commands were added for port management without manual config editing:

#### `--listports` / `-lp` (Commit [`ae88914a3`](https://github.com/Aetherinox/csf-firewall/commit/ae88914a3))

**Function:** `portsList()` - 59 lines added to `src/csf.pl`

**Implementation:**

- Reads `/etc/csf/csf.conf` and extracts `TCP_IN`, `TCP_OUT`, `UDP_IN`, `UDP_OUT` protocol lines
- Parses port lists from config format: `PROTOCOL = "port1,port2,port3"`
- Displays ports grouped by protocol with colored output (blue protocol names, yellow port values)

**Usage:** `csf --listports` or `csf -lp`

#### `--addport` / `-ap` (Commit [`93055acc3`](https://github.com/Aetherinox/csf-firewall/commit/93055acc3))

**Function:** `portAdd()` - 162 lines added

**Implementation:**

- Accepts input format: `PROTOCOL:PORT` or `PROTOCOL=PORT` (e.g., `TCP_IN:8080`)
- Validates protocol (only `TCP_IN`, `TCP_OUT`, `UDP_IN`, `UDP_OUT` accepted)
- Checks port doesn't already exist: `$ports !~ /\b\Q$port\E\b/`
- Appends port to existing list and rewrites configuration file
- Color-coded feedback: success (green), warnings (yellow), errors (red)

**Usage:** `csf --addport TCP_IN:8080` or `csf -ap UDP_IN:5353`

#### `--removeport` / `-rp` (Commit [`5ccd44f17`](https://github.com/Aetherinox/csf-firewall/commit/5ccd44f17))

**Function:** `portRemove()` - 118 lines added

**Implementation:**

- Accepts input format: `PROTOCOL:PORT`
- Splits port list by comma delimiter
- Removes matching port using `grep { $_ ne $port }`
- Rebuilds port list: `join(",", @plist)`
- Rewrites `/etc/csf/csf.conf` with updated configuration

**Usage:** `csf --removeport TCP_IN:8080` or `csf -rp UDP_IN:5353`

### Theme System (Commit [`12f9e1afc`](https://github.com/Aetherinox/csf-firewall/commit/12f9e1afc))

**Scope:** 21 files modified across all platform directories

**CSS Architecture:**

- Converted `configserver.css` from 68 lines to 1,800+ lines with comprehensive theme support
- Implemented CSS custom properties (variables) for theming:
  - Light theme (`:root`): `--bg-color: #ffffff`, `--text-color: #111111`, `--link-color: #0077cc`
  - Dark theme (`[data-theme="dark"]`): `--bg-color: #1e1d1d`, `--text-color: #ffffff`
- Added `@keyframes` animations for fade-in and scale-in transitions

**JavaScript:** `csf.min.js` updated with 130 new lines for theme switching logic

**Files Updated:**

- `src/csf/configserver.css` and `csf.min.js`
- `src/da/images/configserver.css` and `csf.min.js`
- `src/interworx/images/configserver.css` and `csf.min.js`
- `src/ui/images/configserver.css` and `csf.min.js`
- `src/webmin/csf/images/configserver.css` and `csf.min.js`

### License and Insiders System (Commit [`c876be73c`](https://github.com/Aetherinox/csf-firewall/commit/c876be73c))

**New Functions in `src/csf.pl`:** 79 lines added

#### `userLicenseStatus()`

- Checks `$config{SPONSOR_LICENSE}` setting
- Makes HTTPS request to `https://license.configserver.dev/?license=${license}`
- Parses JSON response for `"valid": true` within `"message"` object
- Returns: 0 (invalid/missing) or 1 (valid)

#### `userIsInsider(optional $preCheckedLicense)`

- Validates three conditions:
  1. `SPONSOR_RELEASE_INSIDERS` config enabled (== 1)
  2. `SPONSOR_LICENSE` not empty
  3. License is valid (via `userLicenseStatus()` or pre-checked param)
- Accepts optional parameter to avoid duplicate server requests
- Returns: 0 (Stable channel) or 1 (Insiders channel)

### TTY Detection (Commit [`77df09930`](https://github.com/Aetherinox/csf-firewall/commit/77df09930))

**Changes in `doversion()` function:** 7 lines modified

**Implementation:**

```perl
my $is_tty = -t STDOUT;  # Check if output is terminal

if ( !$is_tty ) {
    # Strip all ANSI color codes for non-terminal output
    # Prevents color codes in web interfaces (CWP, etc.)
}
```

**Impact:** CSF automatically detects output context - colorized for terminals, clean for web panels.

### Output Sanitization (Commit [`1037e4d8a`](https://github.com/Aetherinox/csf-firewall/commit/1037e4d8a))

**New Helper Functions:** 78 lines added to `src/csf.pl`

#### `strip_ansi($text)`

- Removes ANSI escape sequences using regex: `s/\e\[[0-9;]*[A-Za-z]//g`
- Prevents terminal manipulation attacks

#### `sanitize($text)`

- Escapes HTML special characters:
  - `&` → `&amp;`
  - `<` → `&lt;`
  - `>` → `&gt;`
  - `"` → `&quot;`
  - `'` → `&#39;`
- Prevents HTML/JavaScript injection via version strings

### Security: Default Credential Warning (Commit [`ac61b07ca`](https://github.com/Aetherinox/csf-firewall/commit/ac61b07ca))

**Scope:** 424 lines added across `src/csf.pl`, `src/lfd.pl`, `src/global.sh`

**New Logging System:**

- 40+ ANSI color escape codes defined
- Logging functions with color-coded severity:
  - `log_info()` - Blue background for informational
  - `log_warn()` - Orange background for warnings
  - `log_fail()` - Red background for errors
  - `log_pass()` - Green background for success
  - `log_debug()` - Purple background for debug

**Security Check in `dostart()`:**

```perl
if ( $config{UI_USER} eq "" or $config{UI_USER} eq "username" ) {
    log_fail( "Cannot enable CSF web interface. UI_USER has default value" );
    $config{UI} = 0;
}
elsif ( $config{UI_PASS} eq "" or $config{UI_PASS} eq "password" ) {
    log_fail( "Cannot enable CSF web interface. UI_PASS has default value" );
    $config{UI} = 0;
}
```

**Impact:** Prevents web UI from starting with insecure default credentials.

### Security: Content Security Policy (Commit [`37401ee0c`](https://github.com/Aetherinox/csf-firewall/commit/37401ee0c))

**New Configuration Options:**

- `UI_CSP_ENABLED = "0"` - Enable/disable CSP headers
- `UI_CSP_ADVANCED_ENABLED = "0"` - Enable custom CSP rules
- `UI_CSP_ADVANCED_RULE` - Custom CSP rule template

**Default CSP Directives:**

```text
default-src 'none';
img-src 'self' data: https://*.[HOSTNAME] https://*.[HOSTIP];
script-src 'self' 'unsafe-inline';
style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
form-action 'self';
font-src 'self' https://fonts.gstatic.com;
```

**Template Variables:** `[HOSTNAME]`, `[HOSTIP]` for dynamic rules

**Protection:** Prevents XSS, data injection, and clickjacking attacks (OWASP A03:2021, A07:2021).

### Security: Private Network Blocking (Commit [`30405bcff`](https://github.com/Aetherinox/csf-firewall/commit/30405bcff))

**New Configuration Option:** `UI_BLOCK_PRIVATE_NET = "1"` (enabled by default)

**Blocked Ranges:**

- `192.168.x.x` (Class C private)
- `172.16-31.x.x` (Class B private)
- `10.x.x.x` (Class A private)
- Docker/virtual bridge networks

**Impact:** Prevents unauthorized access via local interface IPs and container escape attacks.

### AbuseIPDB Integration (Commit [`f2a2e5206`](https://github.com/Aetherinox/csf-firewall/commit/f2a2e5206))

**File Modified:** `src/csf.blocklists` - 16 lines added

**Template Configuration:**

```text
ABUSEIPDB|86400|10000|https://api.abuseipdb.com/api/v2/blacklist?key=YOUR_API_KEY&plaintext
```

**Format:**

- `86400` - Update interval (1 day)
- `10000` - Minimum abuse score threshold
- URL requires user's API key replacement

**Impact:** Enables integration with AbuseIPDB threat intelligence for automated blocking of known malicious IPs.

### AlmaLinux/Rocky10/RedHat Support (Commit [`036eccb34`](https://github.com/Aetherinox/csf-firewall/commit/036eccb34))

**Files Modified:** 7 files (`src/global.sh` + all install scripts)

**Path Detection:**

```bash
CSF_WEBMIN_SHARE_HOME="/usr/share/webmin"      # Debian, Ubuntu, ZorinOS
CSF_WEBMIN_LIBEXEC_HOME="/usr/libexec/webmin"  # AlmaLinux, RedHat, Rocky 10
```

**Installation Logic:** Checks both paths and installs to correct location based on OS.

**Impact:** Resolves Webmin module installation failures on RHEL-based systems.

### UI: Log Refresh Controls (Commit [`b47dd03a8`](https://github.com/Aetherinox/csf-firewall/commit/b47dd03a8))

**New Configuration Options:**

- `UI_LOGS_REFRESH_TIME = "6"` - Seconds between automatic refreshes
- `UI_LOGS_START_PAUSED = "0"` - Whether logs start paused on page load

**JavaScript Updates in `csfajaxtail.js`:**

- Reads `csfStartPaused` variable from page
- Uses `setInterval()` with 1000ms cycle
- Respects pause flag before countdown
- Pause button shows "Pause" or "Continue" based on state

### UI: Sponsor Visibility Controls (Commits [`bd625f7f9`](https://github.com/Aetherinox/csf-firewall/commit/bd625f7f9), [`aecdc1cfc`](https://github.com/Aetherinox/csf-firewall/commit/aecdc1cfc), [`66402705a`](https://github.com/Aetherinox/csf-firewall/commit/66402705a))

**Configuration Options:**

- `SPONSOR_ICON_HIDE = "0"` - Hide sponsor icon in footer (added as `SPONSOR_HIDE_ICON`, renamed in [`0fa1f0428`](https://github.com/Aetherinox/csf-firewall/commit/0fa1f0428))
- `SPONSOR_LICENSE` - If set, sponsor button hidden automatically

**DisplayUI.pm Logic (current):**

```perl
print "<button id='btn-sponsor'...></button>"
    if !length( $config{SPONSOR_LICENSE} // '' )
    && ( ( $config{SPONSOR_ICON_HIDE} // '' ) ne '1' );
```

**Additional Change:** Removed beating heart animation from sponsor icon (class `heart` removed from CSS).

### UI: Login Failure Notification (Commit [`1498fa5f9`](https://github.com/Aetherinox/csf-firewall/commit/1498fa5f9))

**New Configuration Option:** `UI_RETRY_SHOW_REMAINING = "0"`

**Behavior:**

- Shows notification when login fails
- If enabled, displays count of remaining attempts before lockout
- Helps users understand brute-force protection is active

### UI: Firewall Configuration Gap Fix (Commit [`8853f98f5`](https://github.com/Aetherinox/csf-firewall/commit/8853f98f5))

**Issue:** Extra vertical gaps appearing between first and second lines in the Firewall Configuration web interface.

**Fix:**

- First line: `print "$hl<br>";` (no trailing newline)
- Subsequent lines: `print "$hl<br>\n";` (with trailing newline)
- Added URL detection to convert links to clickable `<a>` tags with `target="_blank"`
- Applied `white-space: pre-wrap; font-family: monospace; line-height: 1.2em;` styling

### Docker Integration Script Rewrite (Commit [`65bfcd75e`](https://github.com/Aetherinox/csf-firewall/commit/65bfcd75e))

**File:** `extras/scripts/docker.sh`
**Changes:** +1,692 / -960 lines (complete rewrite)
**Purpose:** Whitelists Docker container IP addresses in CSF's allow list (`/etc/csf/csf.allow`)

**Architectural Changes:**

| Change           | Before          | After                              |
| ---------------- | --------------- | ---------------------------------- |
| Shell            | `#!/bin/bash`   | `#!/bin/sh` (POSIX compatible)     |
| Package managers | apt-get only    | apt-get, dnf, yum (multi-distro)   |
| Config syntax    | Bash arrays     | POSIX strings                      |

**New Features:**

1. **7-Level Logging System** - Color-coded severity output:
   - `verbose()` - Purple badge for verbose messages
   - `debug()` - Dark badge for debug (dev/dryrun only)
   - `info()` - Blue badge for informational
   - `ok()` - Green badge for success
   - `warn()` - Orange badge for warnings
   - `danger()` - Red badge for danger alerts
   - `error()` - Red badge for fatal errors

2. **Dryrun Mode** - `--dryrun` flag for safe testing without system changes

3. **ASCII Box Formatting** - Professional output presentation:
   - `prinb(title)` - Complete box around title
   - `princ(title)` - Cropped box (left border only)
   - `prinp(title, text)` - Multi-line paragraph box with word-wrap
   - `prin0()` - Horizontal separator line

4. **Multi-Distribution Support** - Package manager detection:

   ```bash
   if command -v apt-get >/dev/null 2>&1; then
       apt-get install -y -qq iptables
   elif command -v dnf >/dev/null 2>&1; then
       dnf install -y iptables
   elif command -v yum >/dev/null 2>&1; then
       yum install -y iptables
   fi
   ```

5. **Enhanced Validation** - `service_exists()` function checks both `/etc/init.d/` and PATH

6. **Version Tracking** - App metadata with version 15.0.9

**Backward Compatible:** Configuration variable names unchanged; only internal architecture modified

**Additional Enhancement (Commit [`aabd6bcc5`](https://github.com/Aetherinox/csf-firewall/commit/aabd6bcc5)):**

- Added command-line flag handling (+249/-164 lines)
- Extended argument parsing for runtime configuration

### OpenVPN Integration Script Rewrite (Commit [`d958f5f65`](https://github.com/Aetherinox/csf-firewall/commit/d958f5f65))

**File:** `extras/scripts/openvpn.sh`
**Changes:** +1,219 / -243 lines (complete rewrite)
**Purpose:** Configures CSF firewall rules to allow OpenVPN server traffic

**Architectural Changes:**

| Change           | Before          | After                              |
| ---------------- | --------------- | ---------------------------------- |
| Shell            | `#!/bin/bash`   | `#!/bin/sh` (POSIX compatible)     |
| Package managers | apt-get only    | apt-get, dnf, yum (multi-distro)   |
| Config syntax    | Bash arrays     | POSIX strings                      |

**New Features:**

1. **7-Level Logging System** - Color-coded severity output (same as Docker script):
   - `verbose()` - Purple badge for verbose messages
   - `debug()` - Dark badge for debug (dev/dryrun only)
   - `info()` - Blue badge for informational
   - `ok()` - Green badge for success
   - `warn()` - Orange badge for warnings
   - `danger()` - Red badge for danger alerts
   - `error()` - Red badge for fatal errors

2. **Dryrun Mode** - `--dryrun` flag for safe testing without system changes

3. **Verbose Mode** - `--verbose` flag for detailed output

4. **Version Tracking** - App metadata with version 15.0.9

5. **Improved Configuration Variables:**
   - `ETH_ADAPTER` - Auto-detected or user-specified ethernet adapter
   - `IP_PUBLIC` - Auto-detected or user-specified public IP
   - `TUN_ADAPTER` - OpenVPN tunnel adapter (usually tun0)
   - `IP_POOL_LIST` - Space-separated list of VPN subnets

6. **Usage Modes:**
   - Automatic: Place in `/usr/local/include/csf/post.d/openvpn.sh`
   - Manual: `chmod +x openvpn.sh && sudo ./openvpn.sh`

**Backward Compatible:** Configuration variable names preserved; internal architecture modernized

### Shell Script POSIX Compliancy Refactoring (Commit [`b8cb8c005`](https://github.com/Aetherinox/csf-firewall/commit/b8cb8c005))

**Scope:** 5 shell scripts refactored for POSIX compliance
**Changes:** +102 / -441 lines (net reduction of 339 lines)

**Files Modified:**

- `src/global.sh` - Primary global functions library
- `src/csfpre.sh` - Pre-firewall hook script
- `src/csfpost.sh` - Post-firewall hook script
- `extras/scripts/docker.sh` - Docker integration
- `extras/scripts/openvpn.sh` - OpenVPN integration

**Key Changes:**

1. **Deprecated Bash-specific Functions** - Removed functions that relied on Bash-only features
2. **POSIX String Handling** - Replaced Bash arrays with POSIX-compatible string operations
3. **Portable Conditionals** - Changed `[[ ]]` to `[ ]` for POSIX compatibility
4. **Function Consolidation** - Merged redundant utility functions

**Impact:** Scripts now work across all POSIX-compliant shells (sh, dash, ash) in addition to Bash, improving compatibility with minimal Linux distributions and containers.

### 2026 Post-Rewrite Sync (releases 15.09, 15.10 and later — through 2026-06-16)

The fork rewrote its git history around February 2026 (see the note under Repository
State). After the rewrite, 131 genuinely new commits (111 touching `src/`) landed
between late January and 2026-06-16, spanning releases 15.09 (2026-02-23) and 15.10
(2026-02-28) plus post-15.10 development. Key changes:

**New Modules:**

- `ConfigServer/Sanitize.pm` ([`7a8a80e6b`](https://github.com/Aetherinox/csf-firewall/commit/7a8a80e6b)) - centralizes output sanitization; `strip_ansi` added in [`418efb136`](https://github.com/Aetherinox/csf-firewall/commit/418efb136), optional `chars` for `html_escape` in [`67e1210f7`](https://github.com/Aetherinox/csf-firewall/commit/67e1210f7)
- `ConfigServer/JSON.pm` ([`7f8a50ffb`](https://github.com/Aetherinox/csf-firewall/commit/7f8a50ffb)) - bundled JSON handling for migrated sponsor/license functions
- `ConfigServer/Perl/URI.pm` ([`417a7e91a`](https://github.com/Aetherinox/csf-firewall/commit/417a7e91a)) - bundles `URI::Escape`; external module requirement removed in [`fdb675e7b`](https://github.com/Aetherinox/csf-firewall/commit/fdb675e7b)
- `ConfigServer/Packages.pm` ([`858da7be3`](https://github.com/Aetherinox/csf-firewall/commit/858da7be3)) - package/dependency handling

**Security (XSS hardening wave, 2026-02-26 to 02-27):**

- [`c016aed1d`](https://github.com/Aetherinox/csf-firewall/commit/c016aed1d) - prevent XSS vulnerabilities; apply encode/escape
- [`c16215455`](https://github.com/Aetherinox/csf-firewall/commit/c16215455) - remove `innerHTML` potential XSS risk
- [`8a621bf31`](https://github.com/Aetherinox/csf-firewall/commit/8a621bf31) - remove `innerHTML` on scrollbar attachment
- [`0f26acd3c`](https://github.com/Aetherinox/csf-firewall/commit/0f26acd3c) - strip SGR escape sequences from exec command output

**ServerCheck / monitoring:**

- [`209005481`](https://github.com/Aetherinox/csf-firewall/commit/209005481) - auto-disable services from `Server Services Check` in web UI
- [`79ccaba65`](https://github.com/Aetherinox/csf-firewall/commit/79ccaba65) - Debian/Ubuntu detection in server distro check
- [`661a71ad4`](https://github.com/Aetherinox/csf-firewall/commit/661a71ad4) - new cPanel security check "Prevent user Nobody from sending email"
- [`acb4fa1ff`](https://github.com/Aetherinox/csf-firewall/commit/acb4fa1ff) - RBL status message lookup table with warning/info levels

**Configuration handling:**

- [`dcb125f37`](https://github.com/Aetherinox/csf-firewall/commit/dcb125f37) - preserve user comments in `csf.conf` across updates
- [`e7e37d3df`](https://github.com/Aetherinox/csf-firewall/commit/e7e37d3df) - dedicated `SECTION:` descriptions in config
- [`51f365ddb`](https://github.com/Aetherinox/csf-firewall/commit/51f365ddb) - `defaults.txt` + default values support in `ConfigServer::Config`
- [`a51a077ab`](https://github.com/Aetherinox/csf-firewall/commit/a51a077ab) - new setting `UI_WEBMIN_SHOW_BUTTON_CONFIG`

**UI / theming:**

- [`3b791a88e`](https://github.com/Aetherinox/csf-firewall/commit/3b791a88e) - dark theme integration; sprites added in [`4d6f4f098`](https://github.com/Aetherinox/csf-firewall/commit/4d6f4f098)
- [`cfd8d7123`](https://github.com/Aetherinox/csf-firewall/commit/cfd8d7123) - CyberPanel theme button synced with defined CSF theme
- [`247cc360c`](https://github.com/Aetherinox/csf-firewall/commit/247cc360c) - version-based cache busting for CSS/JS
- [`1754a2ec7`](https://github.com/Aetherinox/csf-firewall/commit/1754a2ec7) - condensed login retry indicator

**Fixes / misc:**

- [`ee1139396`](https://github.com/Aetherinox/csf-firewall/commit/ee1139396) - Dovecot 2.4 log format support
- [`e972771de`](https://github.com/Aetherinox/csf-firewall/commit/e972771de) - logfile responses for POP3 and IMAP
- [`6b3c62bc2`](https://github.com/Aetherinox/csf-firewall/commit/6b3c62bc2) - sanity check fix for `ST_ENABLE` (#114)
- [`e771ef9a5`](https://github.com/Aetherinox/csf-firewall/commit/e771ef9a5) - resolve `csf.c` compiler warnings for `main()`/`setenv()`
- [`da3f5c13e`](https://github.com/Aetherinox/csf-firewall/commit/da3f5c13e) - lfd logging refactor (HEAD as of 2026-07-05)

### 2026-Q3 Sync (post-15.10, v15.11 prep — through 2026-09-27)

48 commits landed between `da3f5c13e` (2026-06-16) and `0fcf47be1` (2026-09-27);
46 touch `src/` (28 files, +5,947/-1,801 lines net, per `git diff --shortstat`). The other two are CI-only
([`de1aedf67`](https://github.com/Aetherinox/csf-firewall/commit/de1aedf67) release
workflow prep for v15.11, [`96e5daf87`](https://github.com/Aetherinox/csf-firewall/commit/96e5daf87)
`renovate.json`). No new release tag yet; 15.10 is still the latest.

**New option: `LFD_PROCESS_BIND`** ([`a23ffc8cf`](https://github.com/Aetherinox/csf-firewall/commit/a23ffc8cf))

- Default `"0"` (previous behaviour): any lfd process may validate the PID file and
  perform a full shutdown on error.
- `"1"` (any true value): only the master process (`$$ == $masterpid`) runs the PID-file/inode check;
  in `sub shutdown`, a child logs `[SHUTDOWN] Child Process: ...` and exits 0 without
  removing the PID file or stopping the daemon.
- Not listed in `defaults.txt`; `lfd.pl` treats an undefined value as `0`.

**Logging rework** ([`560c20ba5`](https://github.com/Aetherinox/csf-firewall/commit/560c20ba5),
[`b3f100e22`](https://github.com/Aetherinox/csf-firewall/commit/b3f100e22),
[`88b12088e`](https://github.com/Aetherinox/csf-firewall/commit/88b12088e),
[`2c6192684`](https://github.com/Aetherinox/csf-firewall/commit/2c6192684))

- `logfile(message)`, `logfile(status, message)` or `logfile(type, status, message)`;
  types `normal`, `root`, `all`, `DEBUG:0`-`DEBUG:5`.
- `DEBUG:1`-`DEBUG:5` lines are written only when `csf.conf` `DEBUG` is at or above
  that level; `DEBUG:0` is always written.
- Root-only messages go to `lfd-root.log` without loading the CSF config.
- Each line carries a `file:line->sub()` source tag (`::global` outside a sub).

**New modules:**

- `ConfigServer/Debug.pm` ([`0fcf47be1`](https://github.com/Aetherinox/csf-firewall/commit/0fcf47be1),
  788 lines): debug helper (`log()` to stderr; `getopts()`/`dump()` format text) driven by the
  `DEBUG` environment variable, not `csf.conf`. Nothing imports it yet.
- `ConfigServer/Secrets.pm` ([`e789a9d76`](https://github.com/Aetherinox/csf-firewall/commit/e789a9d76),
  71 lines): staged stub with no subs and no trailing `1;`, so `require` fails with
  "did not return a true value". `Debug.pm` lazily requires it (levels 1-4) and then calls
  `redact_obj_log`/`redact_obj_field`, which do not exist yet.

**Security hardening:** URLGet argv execution, URL validation and secret redaction;
Messenger root-uid refusal and `0600` secret file; reCAPTCHA page output escaping;
`index.php` language whitelist; `/0` CIDR rejection. See the URLGet.pm, Messenger.pm,
CheckIP.pm and Messenger Web Files sections above.

**Known issues (static analysis plus minimal Perl reproductions; not run on a live server):**

| Issue | Location | Introduced | Status (2026-12-22) |
| ----- | -------- | ---------- | ------ |
| `ServerCheck.pm` has not compiled on `main` since `209005481` (2026-03-01); the 15.10 release copy compiles. At HEAD, `332a26cde` removed the `sub report {` header, leaving the report body at file scope and an unmatched `}` ("Unmatched right curly bracket"). `csf.pl` and `DisplayUI.pm` both `use ConfigServer::ServerCheck`, so on current `main` the `csf` command and the web UI fail to load, and `ConfigServer::ServerCheck::report()` no longer exists for its two callers. Verified by compiling each revision with stub dependencies. | `ConfigServer/ServerCheck.pm:194`; callers `csf.pl:43`, `csf.pl:6321`, `ConfigServer/DisplayUI.pm:44`, `ConfigServer/DisplayUI.pm:1139` | [`209005481`](https://github.com/Aetherinox/csf-firewall/commit/209005481), [`332a26cde`](https://github.com/Aetherinox/csf-firewall/commit/332a26cde) | Fixed: [`fec1743e3`](https://github.com/Aetherinox/csf-firewall/commit/fec1743e3) |
| `GetIPs.pm` no longer defines `getips()` or uses Exporter, but callers still `use ConfigServer::GetIPs qw(getips)`. The import compiles silently and the call dies with `Undefined subroutine`. In Messenger v1 the call sits inside the child's `eval`, so a reCAPTCHA unblock request fails silently (Google returns a hostname). The `whmcheck` call (cPanel, hostname nameservers) will die the same way once `ServerCheck.pm` compiles again. | `ConfigServer/Messenger.pm:535` (`messenger`), `ConfigServer/ServerCheck.pm:1365` (`whmcheck`); unused import in `RBLCheck.pm:37` | [`371ff5eea`](https://github.com/Aetherinox/csf-firewall/commit/371ff5eea) | Fixed: [`b311fbc0c`](https://github.com/Aetherinox/csf-firewall/commit/b311fbc0c) |
| Same failure mode, older: `ServerCheck.pm` does `use ConfigServer::Sanity qw(sanity)` and calls `sanity()` for each `csf.conf` setting in `firewallcheck`, but `Sanity.pm` no longer exports it (official does). Once `ServerCheck.pm` compiles again, every Server Security Check report will die here. | `ConfigServer/ServerCheck.pm:37`, `ConfigServer/ServerCheck.pm:466` | [`3659719ca`](https://github.com/Aetherinox/csf-firewall/commit/3659719ca) (2026-03-05) | Fixed: [`b311fbc0c`](https://github.com/Aetherinox/csf-firewall/commit/b311fbc0c) |
| Language hardening from `index.php` was not applied to `index.recaptcha.php`, which still uses `substr(HTTP_ACCEPT_LANGUAGE,0,2)` with `file_exists()`. It still sets `CURLOPT_SSL_VERIFYPEER` to `false` for the Google verify call. | `messenger/index.recaptcha.php` | pre-existing (official) | Open |
| `Debug.pm` redaction path (`DEBUG` levels 1-4) requires `Secrets.pm`, which fails to load (no `1;`) and does not define `redact_obj_log`/`redact_obj_field` yet; nothing imports `Debug.pm` yet | `ConfigServer/Debug.pm`, `ConfigServer/Secrets.pm` | [`0fcf47be1`](https://github.com/Aetherinox/csf-firewall/commit/0fcf47be1), [`e789a9d76`](https://github.com/Aetherinox/csf-firewall/commit/e789a9d76) | Fixed: `Debug.pm` removed ([`ac5a010a1`](https://github.com/Aetherinox/csf-firewall/commit/ac5a010a1)), `Secrets.pm` completed ([`57c6cbd36`](https://github.com/Aetherinox/csf-firewall/commit/57c6cbd36)) |

### 2026-Q4 Sync (releases 16.00 to 16.04 — through 2026-12-20)

232 commits landed between `0fcf47be1` (2026-09-27) and `109d7a215` (2026-12-20); 193 touch
`src/` (86 files, +81,689/-48,982 lines). Much of the volume is reformatting: ignoring
whitespace and blank lines the diff is 77 files, +48,682/-16,022. Five modules were added
and `Debug.pm` was removed. All 70 Perl files pass `check-syntax` at HEAD.

**CVE fixes.** The fork changelog credits 16.00 with three CVEs. The CVE records list the
original ConfigServer code as affected with no fixed version. The matching code was
confirmed by reading official v15.00 (`4793f7c`). On AlmaLinux 8, 9 and 10 test VMs, harmless test
commands ran through the first two on v15.00 and were blocked in the patched copy (see Repository
State). The third was not exploited; the mapping is removed there.

| CVE (CVSS 4.0) | Problem | Official v15.00 code | Fork fix |
| -------------- | ------- | -------------------- | -------- |
| [CVE-2026-65638](https://cve.org/CVERecord?id=CVE-2026-65638) (9.2) | Shell injection through a request URL | `ConfigServer/URLGet.pm:264`, `:283`: single-quoted URL inside a command string run by `open3` | [`edb5bd01f`](https://github.com/Aetherinox/csf-firewall/commit/edb5bd01f) |
| [CVE-2026-65639](https://cve.org/CVERecord?id=CVE-2026-65639) (9.5) | Root command injection from a configured allow/deny feed | `linefilter` in `lfd.pl:7900` and `csf.pl:3509`: unvalidated `d=`/`s=` port values reach `iptablescmd` / `syscommand` as a shell string | [`1d1bdb41d`](https://github.com/Aetherinox/csf-firewall/commit/1d1bdb41d), [`36f964e60`](https://github.com/Aetherinox/csf-firewall/commit/36f964e60), [`2f10b088b`](https://github.com/Aetherinox/csf-firewall/commit/2f10b088b) |
| [CVE-2026-67402](https://cve.org/CVERecord?id=CVE-2026-67402) (9.2) | `/usr/bin` mapped as CGI; needs Messenger v3 with HTTPS enabled | `apache.https.txt:33`: `ScriptAlias /local-bin /usr/bin` | [`e29d680fd`](https://github.com/Aetherinox/csf-firewall/commit/e29d680fd) |

- None of the fixes is in fork release 15.10, which has the same `open3` strings and
  `ScriptAlias`; 16.00 is the first fixed release.
- The fork changelog labels CVE-2026-65638 `fix(csget)`. The clearest match is `URLGet.pm`;
  `csget.pl` got its own URL quoting in [`c2b1544a0`](https://github.com/Aetherinox/csf-firewall/commit/c2b1544a0).
- The records also name a separate WebPros-maintained CSF fork, fixed in its 16.30 (first two)
  and 16.31 (third). Its version numbers are unrelated to Aetherinox 16.x.

**Sponsor license and portal** ([`c7de9b22b`](https://github.com/Aetherinox/csf-firewall/commit/c7de9b22b), [`d12a41b9f`](https://github.com/Aetherinox/csf-firewall/commit/d12a41b9f)). `License.pm` contacts
`license.configserver.dev` only when `SPONSOR_LICENSE` is set (when csf starts, and from the
web UI when the cached result is over a day old), and caches the result with a SHA-256 fingerprint of the key. The key is sent in a header, never in a URL.
Clicking the "Portal" button with a valid license also sends `sponsor.configserver.dev` the CSF
version, the open `TCP_IN` ports (`TCP6_IN` with IPv6 enabled) and 15 setting values,
including whether the UI login is weak. `UI_USER` and `UI_PASS` themselves are not sent.

**Known issues at `109d7a215` (static analysis; not run on a live server):**

| Issue | Location | Introduced |
| ----- | -------- | ---------- |
| Setting name typo: the web UI version check reads `URLGET_SSL_DISABLE`, but the setting is `URLGET_SSL_DISABLED`. The opt-out is ignored there, so it always uses HTTPS (fails safe). | `ConfigServer/DisplayUI.pm:5848` | [`e779d13e9`](https://github.com/Aetherinox/csf-firewall/commit/e779d13e9) |
| The Server Check version lookup still uses plain HTTP when `URLGET = "1"`; the 16.04 switch to `URLGET_SSL_DISABLED` missed it | `ConfigServer/ServerCheck.pm:982` | [`60bfb7346`](https://github.com/Aetherinox/csf-firewall/commit/60bfb7346) |
| The `URLGET_SSL_DISABLED` comment says HTTPS is required for blocklist downloads, and the 16.03 changelog says plain HTTP is no longer allowed. `urlget()` still accepts `http://` URLs. | `ConfigServer/URLGet.pm:1311`, `csf.conf:1573` | [`a9a2582ea`](https://github.com/Aetherinox/csf-firewall/commit/a9a2582ea) |
| `DEBUG = "1"` shipped as the `csf.conf` default | `csf.conf:4475` | [`76d7efeaa`](https://github.com/Aetherinox/csf-firewall/commit/76d7efeaa) |
| `UI_UPGRADE_DISABLE` is read by the web UI but is missing from every `csf*.conf` and from the docs | `ConfigServer/DisplayUI.pm:2962` | [`e0d12c5bc`](https://github.com/Aetherinox/csf-firewall/commit/e0d12c5bc) |
| `UI_CSRF`, `URLGET_SSL_DISABLED` and `LFD_PROCESS_BIND` are missing from `defaults.txt`, so Server Check shows no default for them (`UI_CSRF` has its own fallback) | `defaults.txt` | - |
| `index.recaptcha.php` still sets `CURLOPT_SSL_VERIFYPEER` to `false` and uses the unfiltered 2-character language value | `messenger/index.recaptcha.php:16`, `:200` | pre-existing (official) |
| `LF_APACHE_401_PERM` / `LF_APACHE_404_PERM` are still missing from five platform confs (see Platform-Specific Configurations) | platform confs | [`353bfe2c0`](https://github.com/Aetherinox/csf-firewall/commit/353bfe2c0), [`b3a24e6fd`](https://github.com/Aetherinox/csf-firewall/commit/b3a24e6fd) |

---

## Configuration Options Reference

All new configuration options added by the Aetherinox fork:

| Setting                   | Default | Description                                      | Issue |
| ------------------------- | ------- | ------------------------------------------------ | ----- |
| `UI_LOGS_REFRESH_TIME`    | `"6"`   | Seconds between automatic log refreshes          | #25   |
| `UI_LOGS_START_PAUSED`    | `"0"`   | Start with logs paused (1) or running (0)        | #25   |
| `UI_RETRY_SHOW_REMAINING` | `"0"`   | Show remaining login attempts after failure      | -     |
| `UI_BLOCK_PRIVATE_NET`    | `"1"`   | Block login from private network ranges          | -     |
| `UI_CSP_ENABLED`          | `"0"`   | Enable Content-Security-Policy headers           | -     |
| `UI_CSP_ADVANCED_ENABLED` | `"0"`   | Enable custom CSP rules                          | -     |
| `UI_CSP_ADVANCED_RULE`    | (default CSP string) | Custom CSP rule with template variable support; defaults to the full CSP directive string shown in the CSP analysis section | -     |
| `SPONSOR_ICON_ANIM`       | `"0"`   | Enable sponsor icon animation                    | -     |
| `SPONSOR_ICON_HIDE`       | `"0"`   | Hide sponsor icon in footer (renamed from `SPONSOR_HIDE_ICON`) | #72   |
| `SPONSOR_LICENSE`         | `""`    | License key (hides sponsor if set)               | -     |
| `SPONSOR_RELEASE_INSIDERS`| `"0"`   | Enable Insiders release channel                  | -     |
| `UI_WEBMIN_SHOW_BUTTON_CONFIG` | `"1"` | Show the config button in the Webmin module UI | -     |
| `LFD_PROCESS_BIND`        | `"0"`   | `1` = only the lfd parent process may check the PID file and stop the daemon; children log and exit individually | -     |
| `UI_CSRF`                 | `"1"`   | Require a CSRF token for web UI actions that change the server; missing or empty = enabled | -     |
| `URLGET_SSL_DISABLED`     | `"0"`   | `1` = use plain HTTP for `csf.pl` update checks and downloads | -     |

---

## Commit Reference

Base sync commit: [`12c9f7c1f`](https://github.com/Aetherinox/csf-firewall/commit/12c9f7c1f) - Initial sync from official CSF v15.00

Key feature commits:

- [`12f9e1afc`](https://github.com/Aetherinox/csf-firewall/commit/12f9e1afc) - Theme selector (dark/light) - 21 files, +7,231 lines
- [`ae88914a3`](https://github.com/Aetherinox/csf-firewall/commit/ae88914a3) - Port listing command (`--listports/-lp`) - +59 lines
- [`5ccd44f17`](https://github.com/Aetherinox/csf-firewall/commit/5ccd44f17) - Port removal command (`--removeport/-rp`) - +118 lines
- [`93055acc3`](https://github.com/Aetherinox/csf-firewall/commit/93055acc3) - Port addition command (`--addport/-ap`) - +162 lines
- [`c876be73c`](https://github.com/Aetherinox/csf-firewall/commit/c876be73c) - License and insiders functions - +79 lines
- [`bd625f7f9`](https://github.com/Aetherinox/csf-firewall/commit/bd625f7f9) - Sponsor hide icon setting - 8 files
- [`f2a2e5206`](https://github.com/Aetherinox/csf-firewall/commit/f2a2e5206) - AbuseIPDB blocklist template - +16 lines
- [`036eccb34`](https://github.com/Aetherinox/csf-firewall/commit/036eccb34) - AlmaLinux/Rocky10/RedHat support - 7 files
- [`65bfcd75e`](https://github.com/Aetherinox/csf-firewall/commit/65bfcd75e) - Docker integration script rewrite - +1692/-960 lines
- [`aabd6bcc5`](https://github.com/Aetherinox/csf-firewall/commit/aabd6bcc5) - Docker command flags enhancement - +249/-164 lines
- [`d958f5f65`](https://github.com/Aetherinox/csf-firewall/commit/d958f5f65) - OpenVPN integration script rewrite - +1219/-243 lines

Security commits:

- [`edece43f6`](https://github.com/Aetherinox/csf-firewall/commit/edece43f6) - Harden sponsor functionality, eliminate client-side trust
- [`d85665f70`](https://github.com/Aetherinox/csf-firewall/commit/d85665f70) - Sanitize UI, use `textContent` instead of `innerHTML`
- [`ac61b07ca`](https://github.com/Aetherinox/csf-firewall/commit/ac61b07ca) - Default credential warning - 3 files, +424 lines
- [`37401ee0c`](https://github.com/Aetherinox/csf-firewall/commit/37401ee0c) - Content-Security-Policy headers - 7 files
- [`30405bcff`](https://github.com/Aetherinox/csf-firewall/commit/30405bcff) - Private network blocking - 7 files
- [`1037e4d8a`](https://github.com/Aetherinox/csf-firewall/commit/1037e4d8a) - Output sanitization functions - +78 lines
- [`77df09930`](https://github.com/Aetherinox/csf-firewall/commit/77df09930) - TTY detection for safe output - +7 lines

UI commits:

- [`1661d87e5`](https://github.com/Aetherinox/csf-firewall/commit/1661d87e5) - InterWorx iframe scrollbar fix
- [`015a69e65`](https://github.com/Aetherinox/csf-firewall/commit/015a69e65) - CyberPanel iframe scrollbar fix
- [`1f33294d8`](https://github.com/Aetherinox/csf-firewall/commit/1f33294d8) - CyberPanel footer padding fix
- [`c73b72a1e`](https://github.com/Aetherinox/csf-firewall/commit/c73b72a1e) - CSS class tags `value-restricted`, `value-disabled`
- [`522fcc616`](https://github.com/Aetherinox/csf-firewall/commit/522fcc616) - CyberPanel footer with theme selector
- [`69e172605`](https://github.com/Aetherinox/csf-firewall/commit/69e172605) - CWP new footer
- [`54a924443`](https://github.com/Aetherinox/csf-firewall/commit/54a924443) - DirectAdmin new footer
- [`8853f98f5`](https://github.com/Aetherinox/csf-firewall/commit/8853f98f5) - Comment formatting fix
- [`df6dc4651`](https://github.com/Aetherinox/csf-firewall/commit/df6dc4651) - Webmin settings button
- [`b47dd03a8`](https://github.com/Aetherinox/csf-firewall/commit/b47dd03a8) - Log refresh controls
- [`1498fa5f9`](https://github.com/Aetherinox/csf-firewall/commit/1498fa5f9) - Login failure notification
- [`aecdc1cfc`](https://github.com/Aetherinox/csf-firewall/commit/aecdc1cfc) - Sponsor button conditional display
- [`66402705a`](https://github.com/Aetherinox/csf-firewall/commit/66402705a) - Remove heart animation
- [`452ed724d`](https://github.com/Aetherinox/csf-firewall/commit/452ed724d) - GUI config editor formatting fix
- [`fd0bb6db4`](https://github.com/Aetherinox/csf-firewall/commit/fd0bb6db4) - Homepage buttons width fix
- [`43ce1c956`](https://github.com/Aetherinox/csf-firewall/commit/43ce1c956) - Interface header refactoring (lfd.pl)
- [`c95f9ae80`](https://github.com/Aetherinox/csf-firewall/commit/c95f9ae80) - Remove external dependency
- [`2afe04d9f`](https://github.com/Aetherinox/csf-firewall/commit/2afe04d9f) - Style conformity

2026 post-rewrite sync commits (15.09/15.10 and later):

- [`7a8a80e6b`](https://github.com/Aetherinox/csf-firewall/commit/7a8a80e6b) - New `ConfigServer/Sanitize.pm` module
- [`7f8a50ffb`](https://github.com/Aetherinox/csf-firewall/commit/7f8a50ffb) - New `ConfigServer/JSON.pm` module
- [`417a7e91a`](https://github.com/Aetherinox/csf-firewall/commit/417a7e91a) - Bundled `ConfigServer/Perl/URI.pm`
- [`858da7be3`](https://github.com/Aetherinox/csf-firewall/commit/858da7be3) - New `ConfigServer/Packages.pm` module
- [`c016aed1d`](https://github.com/Aetherinox/csf-firewall/commit/c016aed1d) - XSS prevention: encode/escape
- [`c16215455`](https://github.com/Aetherinox/csf-firewall/commit/c16215455) - Remove `innerHTML` XSS risk
- [`3b791a88e`](https://github.com/Aetherinox/csf-firewall/commit/3b791a88e) - Dark theme integration
- [`209005481`](https://github.com/Aetherinox/csf-firewall/commit/209005481) - Auto-disable services (Server Services Check)
- [`dcb125f37`](https://github.com/Aetherinox/csf-firewall/commit/dcb125f37) - Preserve user comments on csf updates
- [`ee1139396`](https://github.com/Aetherinox/csf-firewall/commit/ee1139396) - Dovecot 2.4 log support
- [`da3f5c13e`](https://github.com/Aetherinox/csf-firewall/commit/da3f5c13e) - lfd logging refactor (HEAD as of 2026-07-05)

2026-Q3 sync commits (post-15.10, v15.11 prep):

- [`edb5bd01f`](https://github.com/Aetherinox/csf-firewall/commit/edb5bd01f) - URLGet: argv execution, removes shell command injection
- [`b0e295a28`](https://github.com/Aetherinox/csf-firewall/commit/b0e295a28) - URLGet: reject control chars and non-HTTP(S) URLs
- [`0ac5932f8`](https://github.com/Aetherinox/csf-firewall/commit/0ac5932f8) - URLGet: redact secrets in logs/errors
- [`57b210322`](https://github.com/Aetherinox/csf-firewall/commit/57b210322) - URLGet: remove duplicate request
- [`f9168fa9e`](https://github.com/Aetherinox/csf-firewall/commit/f9168fa9e) - Messenger: refuse root uid/gid
- [`f13f3aa96`](https://github.com/Aetherinox/csf-firewall/commit/f13f3aa96) - Messenger: `recaptcha.php` mode 0600
- [`904d9a65f`](https://github.com/Aetherinox/csf-firewall/commit/904d9a65f) - reCAPTCHA page hardening (output escaping, response validation)
- [`1e7f9ada3`](https://github.com/Aetherinox/csf-firewall/commit/1e7f9ada3) - Messenger `index.php` language whitelist
- [`03e635d44`](https://github.com/Aetherinox/csf-firewall/commit/03e635d44) - CheckIP: reject `/0` prefixes
- [`378f639f1`](https://github.com/Aetherinox/csf-firewall/commit/378f639f1) - CheckIP module update (v15.11)
- [`a23ffc8cf`](https://github.com/Aetherinox/csf-firewall/commit/a23ffc8cf) - New option `LFD_PROCESS_BIND`
- [`b3f100e22`](https://github.com/Aetherinox/csf-firewall/commit/b3f100e22) - Logger rewrite (types, DEBUG levels, root log)
- [`3c061d50f`](https://github.com/Aetherinox/csf-firewall/commit/3c061d50f) - Config: new `getsingle()`
- [`371ff5eea`](https://github.com/Aetherinox/csf-firewall/commit/371ff5eea) - GetIPs rewrite (`getips` → `resolve`; see Known Issues)
- [`e789a9d76`](https://github.com/Aetherinox/csf-firewall/commit/e789a9d76) - New `ConfigServer/Secrets.pm` stub
- [`0fcf47be1`](https://github.com/Aetherinox/csf-firewall/commit/0fcf47be1) - New `ConfigServer/Debug.pm` module (removed in `ac5a010a1`)

2026-Q4 sync commits (releases 16.00 to 16.04):

- [`1d1bdb41d`](https://github.com/Aetherinox/csf-firewall/commit/1d1bdb41d) - lfd: advanced rule validation (CVE-2026-65639)
- [`36f964e60`](https://github.com/Aetherinox/csf-firewall/commit/36f964e60) - New `ConfigServer/LineFilter.pm`, shared by csf and lfd
- [`2f10b088b`](https://github.com/Aetherinox/csf-firewall/commit/2f10b088b) - lfd: argv iptables commands
- [`e29d680fd`](https://github.com/Aetherinox/csf-firewall/commit/e29d680fd) - Apache templates: remove `/local-bin` CGI mapping (CVE-2026-67402)
- [`d7af18ee5`](https://github.com/Aetherinox/csf-firewall/commit/d7af18ee5) - New `ConfigServer/Aegis.pm`, Messenger lockdown
- [`57c6cbd36`](https://github.com/Aetherinox/csf-firewall/commit/57c6cbd36) - `ConfigServer/Secrets.pm` implemented
- [`51d5f7806`](https://github.com/Aetherinox/csf-firewall/commit/51d5f7806) - Logger update with secret redaction
- [`741d9aa61`](https://github.com/Aetherinox/csf-firewall/commit/741d9aa61) - New `ConfigServer/DebugLocal.pm`
- [`baaaea9bd`](https://github.com/Aetherinox/csf-firewall/commit/baaaea9bd) - New `ConfigServer/Validate.pm`
- [`c7de9b22b`](https://github.com/Aetherinox/csf-firewall/commit/c7de9b22b) - New `ConfigServer/License.pm` (in a style commit)
- [`fec1743e3`](https://github.com/Aetherinox/csf-firewall/commit/fec1743e3) - ServerCheck: restore truncated `report`
- [`b311fbc0c`](https://github.com/Aetherinox/csf-firewall/commit/b311fbc0c) - Fix callers of renamed `GetIPs` / `Sanity` subs
- [`60bfb7346`](https://github.com/Aetherinox/csf-firewall/commit/60bfb7346) - ServerCheck redesign
- [`b449d6622`](https://github.com/Aetherinox/csf-firewall/commit/b449d6622) - Web UI CSRF protection (`UI_CSRF`)
- [`7a8df1315`](https://github.com/Aetherinox/csf-firewall/commit/7a8df1315) - CSRF token rotation
- [`08472a3cf`](https://github.com/Aetherinox/csf-firewall/commit/08472a3cf) - SSH log spoofing fix
- [`7c4f675c5`](https://github.com/Aetherinox/csf-firewall/commit/7c4f675c5) - Cloudflare automatic blocks fixed
- [`cbb17beff`](https://github.com/Aetherinox/csf-firewall/commit/cbb17beff) - URLGet: TLS verification for LWP and wget
- [`890c43034`](https://github.com/Aetherinox/csf-firewall/commit/890c43034) - csget: HTTPS enforced for updates
- [`a9a2582ea`](https://github.com/Aetherinox/csf-firewall/commit/a9a2582ea) - New option `URLGET_SSL_DISABLED`
- [`24c869998`](https://github.com/Aetherinox/csf-firewall/commit/24c869998) - Installer code centralized in `global.sh`
- [`a547e3c2c`](https://github.com/Aetherinox/csf-firewall/commit/a547e3c2c) - lfd rewrite with fully qualified calls
- [`109d7a215`](https://github.com/Aetherinox/csf-firewall/commit/109d7a215) - Sanitize upgrade page logs (HEAD)

Refactoring commits:

- [`b8cb8c005`](https://github.com/Aetherinox/csf-firewall/commit/b8cb8c005) - Deprecate global bash functions; POSIX compliancy - 5 files, +102/-441 lines

---

Last updated: 2026-12-22
