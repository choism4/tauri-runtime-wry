# Vendored fork: tauri-runtime-wry 2.12.5

Source: crates.io. License: Apache-2.0 OR MIT (see `Cargo.toml`).
Copied unchanged except for the patch below.

## Host-owned event loop handoff

The Gouri bridge builds a Tauri app inside a process whose main loop belongs to
Gouri, so tao never dispatches proxy events: `run_on_main_thread` and window
getters called off the main thread are queued forever. `set_main_thread_handoff`
lets the host deliver those messages on its main thread. Without a registered
handoff, which is every default Tauri build, behavior is unchanged.

## Windows without a webview

`set_windows_without_webview` keeps the window and Tauri's `WebviewWindow`
record but skips the `WKWebView`. The Gouri bridge dispatches commands through
those records while Gouri draws the real webviews, so hidden ones only cost
WebContent processes. Unused by default Tauri builds.
