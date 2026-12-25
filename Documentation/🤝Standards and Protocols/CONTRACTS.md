# LIB.MAC_LOOKUP contracts

Paths are under `SRC/src/` unless they start with `SRC/`.

## Package and release

| Item | Value | Kept at |
|---|---|---|
| Crate | `apkaudio-maclookup` 2.0.0, edition 2024; binary `mac-lookup` | `SRC/Cargo.toml:2-4`, `:14-16` |
| Dependencies | `apkaudio-contracts` (git, tag `sdk-v2.5`), `ureq` 2.12 | `SRC/Cargo.toml:11-12` |
| Release tag | Plugin crates pin this repository by git tag, at this time `maclookup-v2.5.0`. The `SRC/` tree at that tag is the same as the tree this page describes. | git tags; each consumer's `Cargo.toml` |

## Rust API

Public items: `Mac`, `Oui`, `MacVendors` (`lib.rs:56-57`) and the module `self_test` (`lib.rs:63`).

| Item | Kept at |
|---|---|
| `Mac` (6 bytes): `Clone`, `Copy`, `PartialEq`, `Eq`, `Hash`, `Debug` | `address/mac.rs:19-20` |
| `Display` is `AA:BB:CC:DD:EE:FF` (upper case); `lower()` is lower case | `address/mac.rs:22-27`, `:95` |
| `from_octets`, `from_slice` (first six bytes, `None` if fewer), `octets` | `address/mac.rs:32`, `:38`, `:43` |
| `parse_any`: no vendor filter. Twelve hex digits, or six `:`/`-` groups of 1 or 2 digits, or `aabb.ccdd.eeff`. Other characters are refused. | `address/mac.rs:57-91` |
| `is_vendor_assignable`, `is_zero` | `address/mac.rs:101`, `:106` |
| `from_ipv6`: SLAAC address only, zone index allowed | `address/mac.rs:112-124` |
| `parse`: keeps the hex digits, needs 12, refuses multicast, local and zero OUI | `address/mac.rs:127-140` |
| `oui` | `address/mac.rs:143` |
| `From<[u8; 6]>`, `From<Mac> for [u8; 6]`, `FromStr` (is `parse_any`; error `not a 48-bit MAC address`) | `address/mac.rs:148-166` |
| `Oui`: `Display` is `AA:BB:CC` | `address/oui.rs:12-16` |
| `Oui::parse` (MAC-48 or EUI-64, 12 or 16 hex digits), `as_query`, `from_ipv6` | `address/oui.rs:42`, `:62`, `:88` |
| `MacVendors` is `Clone`; all clones use one table and one worker | `vendors/mod.rs:24-28` |
| `start` (seed and cache file), `start_with_cache(Option<PathBuf>)` (no seed; `None` = no file), `seed_len` | `vendors/mod.rs:38`, `:48`, `:53` |
| Worker thread `mac-vendor-lookup`; the last handle that drops stops it | `vendors/mod.rs:80-99` |
| `vendor(mac) -> Option<String>`: does not block; an unknown OUI goes in the queue one time | `vendors/lookup.rs:17`, `:103-116` |
| `label(mac)`: `<vendor> / <mac>`, or the input string alone | `vendors/lookup.rs:27-32` |
| `vendor_of_any(strings)`: splits on comma, space, tab, `;`. A MAC or EUI-64 goes before an IPv6 address. | `vendors/lookup.rs:45-73` |
| `mac_of_any(strings) -> Option<Mac>`: same split; a written MAC goes before an IPv6 address | `vendors/lookup.rs:83-100` |
| `blocking_vendor(mac)`: waits for its turn; `None` when the day's limit is used | `vendors/lookup.rs:119-150` |
| `known() -> Vec<(Oui, String)>`: named blocks only, in OUI order | `vendors/lookup.rs:153-169` |
| `self_test::{MODULE, self_test(Depth) -> Report, self_test_json(&str) -> String}` | `self_test.rs:33`, `:36`, `:118` |

## Command line

`mac-lookup [--cached] [MAC ...]` (`bin/mac-lookup.rs`).

| Input | Result | Kept at |
|---|---|---|
| `-h`, `--help` (at any position) | Usage on standard error | `bin/mac-lookup.rs:21-25` |
| `--cached` (at any position) | `<OUI><TAB><vendor>` on each line, or `(nothing cached yet ... )` | `bin/mac-lookup.rs:27-36` |
| No argument | One address from each line of standard input; empty lines are ignored | `bin/mac-lookup.rs:38-42`, `:51-53` |

Output for each address: `<vendor> / <mac>`, or `? / <mac>   (no vendor for <OUI>)`, or `? / <mac>   (not a vendor-bearing address)` (`bin/mac-lookup.rs:54-63`). The first `?` form also shows when the request did not succeed.

## Environment

| Variable | Meaning | Kept at |
|---|---|---|
| `APKAUDIO_MAC_CACHE` | The cache file. An empty value is ignored. | `vendors/mod.rs:39-42` |
| `XDG_CACHE_HOME`, else `HOME/.cache` | Default cache file `apkaudio/mac_vendors.tsv` below this folder. If the two are not set, the system temporary folder. | `vendors/cache.rs:56-62` |

The DISCOVERY.Engine images set `APKAUDIO_MAC_CACHE=/var/lib/apkaudio/mac/oui_cache.txt` and mount the volume `apk-audio-mac-lookup-cache`. The engine repository keeps those values, not this one.

## File formats

Cache and seed (`vendors/cache.rs:232-282`, `parse_cache` and `render`). UTF-8 text:

- `OUI<TAB>vendor`, one block on each line. An empty vendor means "IEEE assigned this to nobody". The reader takes any OUI with 6 hex digits.
- `#budget<TAB>day<TAB>spent`: day is the number of UTC days since 1970-01-01. A tally for a different day is ignored.
- `#next<TAB>unix-ms`: the earliest time of the next request. A value more than 61.1 s ahead is ignored (`vendors/budget.rs:80-81`).
- Other lines that start with `#` are comments. The writer adds one comment line and sorts the blocks by OUI.

Write rules:

- A writer holds an exclusive lock on `<cache>.lock` (`vendors/cache.rs:103-123`). It creates the parent folder if necessary.
- It writes `<cache>.<pid>.<number>.tmp`, syncs it and renames it (`vendors/cache.rs:129-144`).
- A merge does not replace a vendor name with "unassigned". In other cases the newer answer wins (`vendors/cache.rs:149-162`).
- If the lock fails, the process uses its own memory for the limits (`vendors/budget.rs:54-60`, `:113-131`).

`SRC/mac_vendors.seed.tsv` has the same line format. It is compiled in with `include_str!` and is read only (`vendors/cache.rs:207`).

The `.gitignore` excludes `SRC/mac_vendors.tsv*` and `SRC/Cargo.lock` (`.gitignore:5-8`).

## External service

`GET https://api.macvendors.com/<OUI>`, OUI as `AA:BB:CC`, no key, 10 s timeout (`vendors/fetch.rs:17-21`).

| Reply | Meaning |
|---|---|
| 200 with text | The vendor (spaces at the ends removed) |
| 200 with no text, or 404 | Unassigned; kept in the cache |
| 429 | Not cached. All users of the cache file wait 60 s (`vendors/budget.rs:103-110`). |
| Other errors | Not cached |

After a 429 or an other error, the worker puts the OUI back in the queue and sleeps 60 s (`vendors/worker.rs:63-69`). `blocking_vendor` returns `None` and does not try again.

Limits kept: 1000 requests each day, one each 1.1 s, 60 s back-off (`vendors/budget.rs:12-22`). The limits are for all processes that share the cache file.

## Self test

`apkaudio_contracts::self_test` (SDK tag `sdk-v2.5`). Module name `maclookup` (`self_test.rs:33`).

Checks, all at depth `self` (`self_test.rs:42-90`): `landing_spots_build`, `a_mac_parses_in_every_spelling_the_bus_uses`, `a_mac_that_is_not_one_is_refused`, `the_vendor_table_loaded`.

The library has no MQTT client. It builds these topics and checks that they are legal (`self_test.rs:98-107`). A host program must do the publish and subscribe. Retain flags come from the SDK. All topics start with `APK.audio/System/Protocols/maclookup/`.

| Topic | Retained | Payload |
|---|---|---|
| `outgoing/selftest` | yes | `engaged` or `off` |
| `outgoing/selftest_run` | no | A depth: `self`, `bus`, `device`, `all` |
| `incoming/selftest` | yes | `engaged` or `off` |
| `incoming/selftest_result` | yes | A verdict: `pass`, `running`, `idle`, `refused`, `fail` |
| `incoming/selftest_report` | yes | The report JSON |

Report JSON, as `self_test_json` returns it (`self_test.rs:118-120`, SDK `self_test.rs`, `Report::to_json`): `module`, `depth`, `verdict`, `passed`, `failed`, `skipped`, `checks[]` (`name`, `depth`, `outcome` = `pass`, `fail` or `skipped`, `detail`; `problem` and `fix` when a problem code is set), and `refused` when the run was refused. An unknown depth word gives a refused report.

## Standards

IEEE 802 MAC-48 and EUI-64; IEEE OUI assignment; modified EUI-64 interface identifiers (SLAAC) with the universal/local bit inverted (`address/oui.rs:88-105`). RFC 4941 privacy addresses give no result.

## Audit coverage

Line-by-line audit. Files read in full:

- `.gitignore`, `README.md`, `SRC/Cargo.toml`, `SRC/mac_vendors.seed.tsv`
- `SRC/src/lib.rs`, `SRC/src/self_test.rs`, `SRC/src/bin/mac-lookup.rs`
- `SRC/src/address/`: `mod.rs`, `mac.rs`, `oui.rs`, `ipv6.rs`
- `SRC/src/vendors/`: `mod.rs`, `state.rs`, `budget.rs`, `cache.rs`, `fetch.rs`, `lookup.rs`, `worker.rs`

No first-party source, configuration or manifest file was left unread. The repository has no Dockerfile, compose file or script. Of `Documentation/`, only this page and the generated `INTERFACES.md` and `SMOKE.md` were read; the other pages and the picture are documentation and were not part of this audit. SDK items (topic retain flags, report JSON) were read in the SDK checkout at tag `sdk-v2.5`. The tests were not run.
