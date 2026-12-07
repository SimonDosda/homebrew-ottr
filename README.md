# Homebrew tap for OTTR

[OTTR](https://simondosda.github.io/ottr/) is the free Postgres client that joins your tables for you.

```bash
brew tap simondosda/ottr
brew trust --cask simondosda/ottr/ottr
brew install --cask ottr
```

Homebrew asks you to trust casks from taps outside its own, hence the second line. The cask always installs the latest release, and OTTR updates itself after that.
