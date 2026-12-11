# Homebrew Tap for Review Desk

Official Homebrew tap for [Review Desk](https://github.com/Tmwakalasya/Review-Desk) — local-first code review app and CLI for coding agents (macOS 15+ Apple silicon).

## Install

```sh
brew install --cask tmwakalasya/tap/review-desk
```

This installs **Review Desk.app** into `/Applications` and links the bundled `review-desk` CLI onto your `PATH`.

## Upgrade

```sh
brew upgrade --cask review-desk
```

## Uninstall

```sh
brew uninstall --cask review-desk
```

Your local review database (`~/Library/Application Support/Review Desk/reviews.db`) is intentionally preserved on uninstall and `--zap`.
