# LIB.MAC_LOOKUP manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

LIB.MAC_LOOKUP (crate `apkaudio-maclookup`) finds the maker of a device from the first three bytes of its MAC address. The three bytes are the OUI. It is a Rust library with one command-line tool, `mac-lookup`.

The library reads its cache first. If it does not know an OUI, it asks `https://api.macvendors.com`.

WARNING: An address lookup sends the OUI to a public internet service. Do not use it where the network must stay closed.

## Before you start

- You must have a Rust tool chain that supports edition 2024.
- An internet connection is necessary for an OUI that is not in the cache.
- The service permits 1000 requests each day, at one request each second.

## Use the tool

1. Open a terminal in `SRC/`.
2. Run `cargo run --bin mac-lookup -- 00:0A:92:FF:FE:01:56:A3`.
3. Read the output line, `<vendor> / <address>`.

To show the cache, run `cargo run --bin mac-lookup -- --cached`.

To look up many addresses, send one address on each line to standard input.

## Use the library

1. Call `MacVendors::start()` one time.
2. Call `vendor(mac)` for each address.
3. If the result is `None`, call it again later. The library asks the service in the background.

## Set the cache file

1. Set `APKAUDIO_MAC_CACHE` to the full path of the file.
2. Give all processes that must share the daily limit the same file.

If you do not set it, the file is `~/.cache/apkaudio/mac_vendors.tsv`, or the same path under `XDG_CACHE_HOME`.

## Built-in data

The library has no screen. This picture shows the vendor list that the compiler puts into each binary.

![The compiled vendor seed: seven OUI blocks and their vendors](../%F0%9F%93%B8Shots/baked-seed.png)

*Output of `cat SRC/mac_vendors.seed.tsv`.*

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| `? / <mac>   (not a vendor-bearing address)` | The address is multicast, set by hand, all zero, or not a MAC. | Use a factory address. |
| `? / <mac>   (no vendor for <OUI>)` | The OUI is not assigned, or the request did not get through. | Try again later. Check the network. |
| Names do not show after many devices. | The daily limit is used. | Wait until the next UTC day. |
| A container asks again for known addresses. | The containers do not share a cache file. | Mount one volume and set `APKAUDIO_MAC_CACHE`. |
| A phone row has no vendor. | The phone uses a private address. | This is correct. There is no vendor to show. |

## Limits

- A name can arrive some seconds after the device appears.
- The library does not remove old cache lines. An "unassigned" answer stays until you delete the file.
- The file lock is advisory. A process that cannot lock the file uses its own limit.
