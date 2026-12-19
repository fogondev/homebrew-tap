# Fogón releases

This repository holds the releases of [Fogón](https://fogon.dev) and its [Homebrew](https://brew.sh) tap,
`fogondev/tap`. Fogón is a software kitchen: a desktop app and a command line that run one AI agent per project, in a
sandbox on your machine, and turn what you ask for into pull requests ready to review.

Step by step, with the requirements: **https://fogon.dev/download**

## Install

### Desktop app (macOS)

1. Download `Fogon-<version>-universal.dmg` from the [latest release](https://github.com/fogondev/homebrew-tap/releases).
   It runs on Apple silicon and Intel.
2. Open it and drag Fogón to Applications.
3. Fogón is not notarized by Apple yet, so macOS blocks it the first time. Open System Settings › Privacy & Security,
   scroll to the message about Fogon and click **Open Anyway**. You only do this once.

The app carries the command line inside it: Settings › General › Tools › Command line tools › **Install**.

### Command line (macOS and Linux)

```sh
brew install fogondev/tap/fogon
```

This installs `fogon`, the kitchen's daemon `fogond`, and `fogon-mcp`. Every release also has a `.tar.gz` archive for
macOS (Apple silicon, Intel) and Linux (arm64, x86_64). The Linux binaries are static, so they run on any distribution.

### Update

```sh
brew upgrade fogon
```

For the app, download the new `.dmg` and replace the app in Applications. There are no automatic updates yet.

## Check a download

Each release lists the SHA-256 of every file in `SHA256SUMS`. Put the files next to it and run:

```sh
shasum -a 256 -c SHA256SUMS --ignore-missing     # macOS
sha256sum -c SHA256SUMS --ignore-missing         # Linux
```

## Versions

A version is the year, the month and a release number: `2026.12.0`. Before it is stable, it carries its stage:

| Stage | Example | What it means |
| --- | --- | --- |
| alpha | `2026.12.0-alpha.1` | An early release for testers. Things change between versions, and stored data may need a reset |
| beta | `2026.12.0-beta.1` | Complete for that version, out for wider testing |
| rc | `2026.12.0-rc.1` | A release candidate: it becomes the release unless a bug turns up |
| stable | `2026.12.0` | The release |

Releases with a stage are marked as pre-releases.

## Feedback

Open an [issue](https://github.com/fogondev/homebrew-tap/issues) with your version (`fogon --version`, or the app's
sidebar) and what you were doing.

## About this repository

The releases and `Formula/fogon.rb` are published by Fogón's release tooling. Please do not edit the formula by hand:
the next release overwrites it. Fogón is licensed under the MIT license or the Apache License 2.0, at your option.
Each archive includes both.
