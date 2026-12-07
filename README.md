# homebrew-eyb

Homebrew tap for [EYB Desktop](https://github.com/lisa-eyb-work/eyb-desktop).

```bash
brew tap lisa-eyb-work/eyb
brew install --cask eyb-desktop
```

The cask installs the release zip from the main repository. The app is not signed
with an Apple Developer ID, so the first launch needs right-click -> Open.

The cask in this tap is a copy of `Casks/eyb-desktop.rb` in the main repository;
that copy is the source of truth.
