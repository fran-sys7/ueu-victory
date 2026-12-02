# ueu-victory

**Ultimate Edition Unlock** patch for **Victory** repositories.

This repository provides a patched `xstore.rs` module for `victory-hle` that marks the Ultimate Edition durable add-ons as owned in the offline `XStore` HLE implementation:

- `9PN4LLBR8RCH` — Ultimate Edition Upgrade
- `9PLVSSH8849X` — Vintage Vice City Pack

## Contents

- `crates/victory-hle/src/modules/xstore.rs` (packaged in `unlock.zip`)

## How to Apply

1. **Open your `Victory` repository**
   Navigate to the root directory of your local `Victory` repository.

2. **Download `unlock.zip`**
   Download `unlock.zip` from this repository (or clone this repo).

3. **Extract and overwrite `xstore.rs`**
   Extract `unlock.zip` into the **root directory** of your `Victory` repository so it replaces the existing file at:
   ```text
   crates/victory-hle/src/modules/xstore.rs
   ```

4. **Verify the change (optional)**
   Check that only `xstore.rs` was modified:
   ```bash
   git status
   git diff crates/victory-hle/src/modules/xstore.rs
   ```

5. **Rebuild**
   Recompile your `Victory` workspace with Cargo:
   ```bash
   cargo build --release
   ```

## Notes

- Because this replaces `xstore.rs` directly, if your `Victory` repository has newer upstream changes to `crates/victory-hle/src/modules/xstore.rs`, review the diff before overwriting.
