## MODIFIED Requirements

### Requirement: Install from the published npm tarball
The formula SHALL install the `yodaman` package from the npm registry tarball named by its `url`, and MUST verify it against `sha256`. The url SHALL have the form `https://registry.npmjs.org/yodaman/-/yodaman-<version>.tgz`, so Homebrew reads the version from it.

#### Scenario: Install
- **WHEN** the user runs `brew install Yoda-Man/yodaman/yodaman`
- **THEN** Homebrew downloads the formula's `url` and checks the file against its `sha256`

#### Scenario: Tap first
- **WHEN** the user runs `brew tap Yoda-Man/yodaman` and then `brew install yodaman`
- **THEN** the same formula installs
