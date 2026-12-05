# Tapdeck Releases

Signed, Apple-notarized macOS builds for **Tapdeck** — a native Swift 6 programmable trackpad gesture command deck for Apple Silicon Macs (macOS 26 Tahoe and newer).

## Install

### Homebrew

```bash
brew install --cask prerakgada/tap/tapdeck
```

### Direct Download

Download the latest `Tapdeck-*.dmg` from [GitHub Releases](https://github.com/PrerakGada/tapdeck-releases/releases/latest), open it, and drag **Tapdeck.app** into **Applications**.

## Automatic Updates

Installed copies of Tapdeck check the signed Sparkle feed at `appcast.xml` automatically and verify every update archive against Tapdeck's EdDSA public key before extraction.
