# CLAUDE.md

This is a **downstream fork** of [`tauri-apps/wry`](https://github.com/tauri-apps/wry),
not the upstream project. It carries one patch and is consumed by our app as a git
dependency.

**Before touching the fork's purpose, version, or branches, read [`PATCH.md`](./PATCH.md).**
It documents the single downstream change (removing the unconditional
`set_enable_preedit(false)` in `src/webkitgtk/mod.rs` so CJK inline IME works), the
version-matching constraint with the consumer (Dioxus), and the bump/rebase workflow.

Key facts:
- Consumed branch: **`patch-hoci`** (stable name, reused across version bumps)
- Fork remote `ds` → `eldenpark/wry`; upstream remote `origin` → `tauri-apps/wry`
- The fork's `Cargo.toml` `version` must match the `wry` version the consumer pins,
  or the `[patch]`/git override fails to resolve. See PATCH.md for how to bump.
