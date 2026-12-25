# LIB.MAC_LOOKUP contracts

Paths are under `SRC/src/`.

## Rust API

| Item | Kept at |
|---|---|
| `Mac`: `from_octets`, `from_slice`, `octets`, `parse_any`, `parse`, `from_ipv6`, `lower`, `oui`, `is_vendor_assignable`, `is_zero`, `Display` (`AA:BB:..`), `FromStr` | `address/mac.rs` |
| `Oui`: `parse` (MAC-48 or EUI-64), `from_ipv6`, `as_query`, `Display` | `address/oui.rs:42`, `:88`, `:62` |
| `MacVendors::{start, start_with_cache, seed_len}` | `vendors/mod.rs` |
| `vendor`, `label`, `vendor_of_any`, `mac_of_any`, `blocking_vendor`, `known` | `vendors/lookup.rs` |
| `self_test::{MODULE, self_test, self_test_json}` | `self_test.rs:33`, `:36`, `:118` |

## Command line

`mac-lookup [--cached] [MAC ...]` (`bin/mac-lookup.rs`). With no address it reads standard input. `-h` and `--help` print the usage on standard error.

Output: `<vendor> / <mac>`, or `? / <mac>   (no vendor for <OUI>)`, or `? / <mac>   (not a vendor-bearing address)`. `--cached` prints `<OUI><TAB><vendor>`.

## Environment

| Variable | Meaning |
|---|---|
| `APKAUDIO_MAC_CACHE` | The cache file (`vendors/mod.rs`, `start`) |
| `XDG_CACHE_HOME`, `HOME` | Default cache folder `apkaudio/mac_vendors.tsv` (`vendors/cache.rs`, `default_cache_path`) |

## File formats

Cache and seed (`vendors/cache.rs`, `parse_cache` and `render`):

- `OUI<TAB>vendor`, one block on each line. An empty vendor means "IEEE assigned this to nobody".
- `#budget<TAB>day<TAB>spent`: day is the UTC day number.
- `#next<TAB>unix-ms`: the earliest time of the next request.
- Other lines that start with `#` are comments.
- A writer holds an exclusive lock on `<cache>.lock`, merges, writes a temporary file, and renames it.

`SRC/mac_vendors.seed.tsv` is compiled in with `include_str!` and is read only.

## External service

`GET https://api.macvendors.com/<OUI>` with a 10 s timeout (`vendors/fetch.rs`). 200 with text is the vendor. 200 with no text or 404 is "unassigned". 429 starts a 60 s wait. Other errors are not cached.

Limits kept: 1000 requests each day, one each 1.1 s (`vendors/budget.rs:12-22`).

## Standards

IEEE 802 MAC-48 and EUI-64; IEEE OUI assignment; modified EUI-64 interface identifiers (SLAAC) with the universal/local bit inverted (`address/oui.rs`, `from_ipv6`). RFC 4941 privacy addresses give no result.

## Self test

`apkaudio_contracts::self_test` (SDK tag `sdk-v2.5`). Checks: `landing_spots_build`, `a_mac_parses_in_every_spelling_the_bus_uses`, `a_mac_that_is_not_one_is_refused`, `the_vendor_table_loaded`.
