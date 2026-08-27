> **⚠️ ARCHIVED (2026-08-27).** `rp` / this repo is deprecated and no longer maintained. Use [`rootcause-cli`](https://github.com/rootcause-org/rootcause-cli) (`rc`) instead.

# homebrew-replypen

Homebrew tap for [`rp`](https://github.com/rootcause-org/replypen-cli) — the static-token scriptable
client over replypen's `/api/v1/debug` (trace threads, audit triage, detect providers).

## Install

```sh
brew install rootcause-org/replypen/rp
```

That one command taps this repo and installs `rp` in a single step. To upgrade later:

```sh
brew upgrade rp
```

> Why its own tap (not `rootcause-org/homebrew-tap`)? The sibling `rc` cask already lives in
> `homebrew-tap`, and a GitHub org can't host two repos of the same name. So replypen gets this
> dedicated tap, which Homebrew addresses as `rootcause-org/replypen`.

## How it stays up to date

You don't edit `Casks/rp.rb` by hand. On every [replypen-cli](https://github.com/rootcause-org/replypen-cli)
release, GoReleaser cross-compiles the binaries, publishes the GitHub Release, and **auto-commits a
fresh `Casks/rp.rb`** to this repo pointing at the new version + checksums. The `Casks/` dir is
otherwise empty (just a `.gitkeep`).

It's a **cask, not a formula**: a cask installs the prebuilt binary by linking it (no Ruby
sandbox/PTY), sidestepping a macOS PTY-allocation bug that breaks non-bottled formula installs on some
setups. Casks are macOS-only — Linux/WSL and Windows install via the
[`replypen-cli` install scripts](https://github.com/rootcause-org/replypen-cli#install) or
`go install github.com/rootcause-org/replypen-cli/cmd/rp@latest`.

## One-time prerequisites (already set up)

For the auto-commit to work:

1. This repo (`rootcause-org/homebrew-replypen`) exists and is **public** (Homebrew taps must be readable).
2. A repo secret `HOMEBREW_TAP_GITHUB_TOKEN` with **`contents:write`** on this repo is configured in
   the **replypen-cli** repo. The default `GITHUB_TOKEN` in that repo's Actions is scoped to
   replypen-cli only and can't push here, so GoReleaser uses this dedicated token to commit `Casks/rp.rb`.
