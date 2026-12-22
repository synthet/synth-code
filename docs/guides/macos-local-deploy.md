---
type: Guide
title: macOS Local Deploy
description: Build, ad-hoc sign and install the Synth Code app on this Mac without an Apple Developer account.
resource: guides/macos-local-deploy.md
tags: [docs, guides, macos, build]
timestamp: 2026-12-22T20:30:00Z
okf_version: 0.1
---

# macOS local deploy (Synth Code)

Parent: [guides/INDEX.md](INDEX.md) · Hub: [DEVELOPMENT.md](../DEVELOPMENT.md)

Build a double-clickable **Synth Code** `.app` from your working checkout and
install it into `/Applications`, with no Apple Developer account, notarization,
or DMG. The app is ad-hoc codesigned, so it is valid only on this Mac.

## Prerequisites

- **Full Xcode**, not just the Command Line Tools. The Metal shader compiler
  must resolve: `xcrun -f metal` should print a path. Select it with
  `sudo xcode-select -s /Applications/Xcode.app`.
- The **Rust toolchain** pinned by `rust-toolchain.toml` (rustup installs it
  automatically on first `cargo` invocation).
- The **zed fork of cargo-bundle** (`cargo-bundle v0.6.1-zed`). The deploy
  script installs it on first run into an isolated root `~/.cargo-zed-bundle`
  so it does not clobber a plain `cargo-bundle` used by other projects.

## Run

```bash
./script/macos/deploy             # build release + install + launch
./script/macos/deploy --no-open   # build + install, do not launch
./script/macos/deploy --skip-build --no-open   # reuse last release build
./script/macos/deploy --copy-only              # re-install the last bundle only
./script/macos/deploy --install-dir ~/Applications   # install elsewhere
```

## What it does

1. `script/generate-licenses` — bakes the third-party license text into the
   binary (Zed reads it at runtime).
2. `cargo build --release --package zed --package cli --target <host triple>`.
3. `cargo bundle` (zed fork) builds `Synth Code[ Dev].app`. The bundle name and
   identifier come from `[package.metadata.bundle-<channel>]` in
   `crates/zed/Cargo.toml`, selected by `ZED_RELEASE_CHANNEL`
   (default `stable`, as in `script/bundle-mac`).
4. Copies the freshly built `synth-code` and `cli` binaries into
   `Contents/MacOS/`, plus `Document.icns` and the channel's
   `embedded.provisionprofile`.
5. Ad-hoc codesigns the bundle with a stripped copy of `zed.entitlements`
   (drops `com.apple.developer.associated-domains`, which needs a real Apple
   signing identity). If an `Apple Development` identity exists in the keychain
   it is used instead of ad-hoc; both launch locally.
6. Verifies the signature, then `rm -rf` the old copy in `/Applications`,
   `ditto` the new one in, clears the `com.apple.quarantine` xattr, verifies the
   installed copy, and (unless `--no-open`) launches it.

## What it deliberately skips (vs `script/bundle-mac`)

- DMG creation (`hdiutil`, `dmg-license`, `npm install -g dmg-license`).
- Apple notarization / stapling.
- Downloading the bundled dugite `git` binary.
- Sentry debug-symbol upload.
- Building `remote_server`.

If you need a signed, notarized DMG for distribution, use the upstream
`script/bundle-mac` with the `MACOS_CERTIFICATE` / `APPLE_NOTARIZATION_*`
environment variables set.

## Gotchas

- The deploy builds the `stable` channel (`Synth Code`). For another channel, set
  the variable: `ZED_RELEASE_CHANNEL=dev ./script/macos/deploy` builds
  `Synth Code Dev`. Do not edit `crates/zed/RELEASE_CHANNEL`.
- **Data from Synth Zed builds that used the `Zed` folders is not migrated.** The
  app migrates only `SynthZed` folders. Copy `~/.config/zed` to
  `~/.config/synthcode` and `~/Library/Application Support/Zed` to
  `~/Library/Application Support/SynthCode` before the first launch.
- Universal links / associated domains do not work in an ad-hoc build; that
  entitlement is stripped on purpose.
- If Gatekeeper still nags, re-run — the deploy clears the quarantine xattr, but
  a manually copied bundle may re-acquire it.

## Troubleshooting: `scode <file>` hangs

Symptom: the `scode` CLI never returns and no file opens, while the app is
running and responsive. `~/Library/Logs/SynthCode/SynthCode.log` shows:

```
ERROR [zed::zed::open_listener] unhandled url: zed-cli://org.rust-lang.ipc-channel....
```

Cause: the CLI and the app disagree on the handoff URL scheme. The rebrand
changed the app to accept only `synthcode-cli://` (`crates/zed/src/zed/open_listener.rs`),
so the CLI must build the same scheme in `crates/cli/src/main.rs`
(`let url = format!("synthcode-cli://{server_name}")`). If it still sends
`zed-cli://`, the app drops the request and the CLI waits forever on its IPC
handshake.

Check after every deploy (`scode` must be on your `PATH`; the app's
`cli: install cli binary` action links it into `/usr/local/bin`):

```bash
grep -n 'cli://{server_name}' crates/cli/src/main.rs   # must say synthcode-cli
perl -e 'alarm 20; exec @ARGV' scode /tmp/some-file.txt; echo "exit=$?"   # exit=0 in <1s
```

To test a patched CLI without redeploying the app:

```bash
cargo build --release -p cli
target/release/cli --zed "/Applications/Synth Code.app" /tmp/some-file.txt
```

## Make Synth Code the default app for text files

The deploy does not change file associations. To make Finder, `open`, and
double-click use Synth Code for JSON, YAML, Markdown, and plain text files, set
the LaunchServices handlers with [`duti`](https://github.com/moretension/duti)
(`brew install duti`):

```bash
B=io.github.synthet.code   # bundle id on the stable channel; check with:
# defaults read "/Applications/Synth Code.app/Contents/Info" CFBundleIdentifier

for u in public.json public.yaml net.daringfireball.markdown public.plain-text; do
  duti -s "$B" "$u" all
done
for e in json yaml yml md markdown txt toml; do
  duti -s "$B" ".$e" all
done
```

Verify, and restart Finder if it still shows the old icons:

```bash
for e in json yaml yml md markdown txt toml; do echo -n "$e: "; duti -x "$e" | head -1; done
killall Finder
```

Every line should print `Synth Code`.

Notes:

- Associations are keyed by **bundle id**, not by path, so they survive a
  redeploy (`rm -rf` + `ditto` of the same app).
- Another `ZED_RELEASE_CHANNEL` has another bundle id (for example
  `dev` → `io.github.synthet.code-dev`). Re-run the commands with the new id.
- The app's `Info.plist` declares `json`, `md`, `toml`, `txt` and plain text,
  but not YAML or `.markdown`. `duti` still binds those, because LaunchServices
  accepts a handler for any UTI or extension you assign explicitly.
