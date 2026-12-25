# LIB.MAC_LOOKUP character

## What it cares about

A readable table, at no cost to the discovery thread and with good manners to a free service. The crate comment starts with the reason: a table that lists `00:07:F5:FF:FE:00:54:72` four times "is technically complete and practically useless" (`SRC/src/lib.rs`).

## Its voice

- "The budget is the design" (`SRC/src/lib.rs`).
- "A 404 means IEEE never assigned that block. Asking again tomorrow will not change that" (`SRC/src/lib.rs`).
- "or a restart loop spends the day's budget by lunchtime" (`SRC/src/lib.rs`).
- "do not wait out someone else's wrong clock" (`SRC/src/vendors/budget.rs:79`).
- "Losing the cache costs budget, never correctness." (`SRC/src/vendors/cache.rs:32-33`).
- "A library whose callers are invisible gets changed as though it had none" (`SRC/src/lib.rs`). The crate lists its thirteen callers.

## Odd choices and their scars

| Choice | Scar |
|---|---|
| The limit is charged in the shared file. | Twelve containers could spend twelve days of allowance in one; the last writer erased the answers of the others (`vendors/cache.rs:8-14`). |
| The CLI waits for its turn in the same gate. | Five fast CLI runs were five requests in one second, and the service complained (`vendors/budget.rs`, `take_slot`). |
| `ureq`, not `reqwest`. | Every caller is a blocking thread; one GET does not justify tokio (`SRC/Cargo.toml`). |
| Group addresses are refused before the network. | AVDECC's discovery address would "burn the daily budget on `91:E0:F0`" (`address/oui.rs`). |
