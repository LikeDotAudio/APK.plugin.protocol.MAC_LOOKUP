# LIB.MAC_LOOKUP development ideas

Directions that the code and comments show. Work items are only in the monorepo `roadmap.htm`.

- **One MAC helper for all plugins.** `Mac::parse_any`, `from_octets` and `lower` were added to replace private copies in other plugins (`SRC/src/address/mac.rs`).
- **Names from addresses that are not MACs.** `Oui::from_ipv6` gets a vendor for DNS-SD rows that have no MAC column (`SRC/src/address/oui.rs:66`). A stated MAC wins over an inferred one (`vendors/lookup.rs`, `vendor_of_any`).
- **A shared file is the coordinator.** The processes do not talk to each other. A lock and a file give one limit and one cache (`vendors/cache.rs`).
- **Never block, then catch up.** `vendor()` returns `None` and the name appears on a later flush. Callers must publish again to show it.
