# Downstream `wry` patch

This repository is a **downstream fork** of [`tauri-apps/wry`](https://github.com/tauri-apps/wry).
It exists to carry a single change that upstream does not (yet) ship, and to be
consumed as a git dependency by our application.

- Upstream remote: `origin` → `https://github.com/tauri-apps/wry`
- Our fork remote: `ds` → `git@github.com:eldenpark/wry.git`
- **Branch consumed by our app: `patch-hoci`** (stable name — reused across bumps)

## The patch

One change only, in `src/webkitgtk/mod.rs` (`set_webview_settings`): remove the
unconditional `set_enable_preedit(false)` call.

```diff
   fn set_webview_settings(webview: &WebView, attributes: &WebViewAttributes) {
-    // Disable input preedit,fcitx input editor can anchor at edit cursor position
-    if let Some(input_context) = webview.input_method_context() {
-      input_context.set_enable_preedit(false);
-    }
-
     // use system scrollbars
```

**Why:** upstream disables IME preedit unconditionally (introduced in 0.29.0 to
work around an fcitx popup-positioning bug). On modern webkit2gtk-4.1 that bug is
gone, and the call breaks **inline IME preedit for CJK users** — they can't see
composition text inline. Removing it restores correct CJK input.

Commit subject: `revert(webkitgtk): do not unconditionally disable IME preedit`

## The issue we keep hitting: version matching

Our consumer (Dioxus) pins a specific upstream `wry` version, e.g.
`wry = { version = "0.53.5", ... }`. For our `[patch]` / git override to resolve
cleanly **without a version-mismatch error**, the fork's `Cargo.toml` `version`
must equal the version the consumer expects.

That means **every time the consumer bumps `wry`, the fork must be re-based onto
the matching upstream tag** so its version string lines up. If they drift, the
build fails to resolve the patched dependency.

| Where | What pins the version |
|---|---|
| Consumer (Dioxus) | `wry = "X.Y.Z"` in its workspace `Cargo.toml` |
| This fork | `version = "X.Y.Z"` in `Cargo.toml`, set by the upstream tag we branch from |

Current state: `patch-hoci` is based on upstream tag `wry-v0.53.5` →
`version = "0.53.5"`, matching **Dioxus 0.7.9**'s pin. (Note: Dioxus `main`
has since moved to wry `0.55.1`; bump the fork when our app upgrades Dioxus.)

## Bumping to a new upstream version

The patch is one isolated deletion against code that has been byte-stable across
0.53–0.55, so a rebase replays cleanly:

```bash
git fetch origin --tags
git rebase --onto wry-v<new> wry-v<old> patch-hoci   # replay the preedit revert onto the new tag
git push ds patch-hoci --force-with-lease
```

Then point the consumer at it (only the version string changes):

```toml
wry = { git = "https://github.com/eldenpark/wry", branch = "patch-hoci" }
```

If a rebase ever conflicts, it means upstream touched `set_webview_settings`.
Re-derive the deletion by hand against the new code.

## Long-term exit

The clean fix is upstream making preedit configurable (default `false`) instead
of hard-coding it, so we can drop the fork and set a knob. Until that lands, this
fork is the workaround.
