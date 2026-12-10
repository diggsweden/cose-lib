# Development Guide

This guide outlines core essentials for developing in this project.

## Table of Contents

- [Setup and Configuration](#setup-and-configuration)
  - [Prerequisites - Linux](#prerequisites---linux)
  - [Prerequisites - macOS](#prerequisites---macos)
  - [IDE Setup](#ide-setup)
  - [Consuming SNAPSHOTS](#consuming-snapshots-from-maven-central)
- [Development Workflow](#development-workflow)
  - [Quick Start](#quick-start)
  - [Available Commands](#available-commands)
  - [Testing and Verification](#testing-formatting-and-checkstyle)
  - [Documentation](#documentation)
  - [Pull Request Process](#pull-request-workflow)
- [Release Process](#the-release-workflow)
  - [CI Release](#ci-release-process)
  - [Local Release](#local-release-process)
  - [Troubleshooting](#troubleshooting)

## Setup and Configuration

### Prerequisites - Linux

1. Install [mise](https://mise.jdx.dev/) (manages linting tools):

   ```bash
   curl https://mise.run | sh
   ```

2. Activate mise in your shell:

   ```bash
   # For bash - add to ~/.bashrc
   eval "$(mise activate bash)"

   # For zsh - add to ~/.zshrc
   eval "$(mise activate zsh)"

   # For fish - add to ~/.config/fish/config.fish
   mise activate fish | source
   ```

   Then restart your terminal.

3. Install pipx (needed for reuse license linting):

   ```bash
   # Debian/Ubuntu
   sudo apt install pipx
   ```

4. Install project tools:

   ```bash
   mise install
   ```

### Prerequisites - macOS

1. Install [mise](https://mise.jdx.dev/) (manages linting tools):

   ```bash
   brew install mise
   ```

2. Activate mise in your shell:

   ```bash
   # For zsh - add to ~/.zshrc
   eval "$(mise activate zsh)"

   # For bash - add to ~/.bashrc
   eval "$(mise activate bash)"

   # For fish - add to ~/.config/fish/config.fish
   mise activate fish | source
   ```

   Then restart your terminal.

3. Install newer bash than macOS default:

   ```bash
   brew install bash
   ```

4. Install pipx (needed for reuse license linting):

   ```bash
   brew install pipx
   ```

5. Install project tools:

   ```bash
   mise install
   ```

### Quick Start

```shell
# Install all development tools
mise install

# See all just tasks
just

# Setup shared linting tools
just setup-devtools

# Run all quality checks
just verify
```

### IDE Setup

#### VSCode

1. Install [Checkstyle For Java](https://marketplace.visualstudio.com/items?itemName=shengchen.vscode-checkstyle)

2. Open workspace settings - settings.json (for example with Ctrl+Shift+P → Preferences: Workspace Settings (JSON)) and add:

   ```json
   "[java]": {
       "editor.defaultFormatter": "redhat.java",
   },
   "java.format.settings.url": "development/format/eclipse-java-google-style.xml",
   "java.format.settings.profile": "GoogleStyle",
   "editor.formatOnSave": true,
   "java.checkstyle.configuration": "development/lint/google_checks.xml",
   "java.checkstyle.version": "1x.xx.x"
   ```

#### IntelliJ

1. **Code Style**
   - Settings → `Editor → Code Style → Java`
   - Click gear → `Import Scheme → Eclipse XML Profile`
   - Select `development/format/eclipse-java-google-style.xml`

2. **Checkstyle**
   - Install "CheckStyle-IDEA" plugin
   - Settings → `Tools → Checkstyle`
   - Click the built-in Google Style Check

### Consuming SNAPSHOTS from Maven Central

Configure your pom.xml with:

```xml
<repositories>
  <repository>
    <name>Central Portal Snapshots</name>
    <id>central-portal-snapshots</id>
    <url>https://central.sonatype.com/repository/maven-snapshots/</url>
    <releases>
      <enabled>false</enabled>
    </releases>
    <snapshots>
      <enabled>true</enabled>
    </snapshots>
  </repository>
</repositories>
```

## Development Workflow

### Available Commands

Run `just` to see all available commands. Key commands:

| Command | Description |
|---------|-------------|
| `just verify` | Run all checks (lint + test) |
| `just lint-all` | Run all linters |
| `just lint-fix` | Auto-fix linting issues |
| `just test` | Run tests (mvn verify) |
| `just build` | Build project |
| `just clean` | Clean build artifacts |

#### Linting Commands

| Command | Tool | Description |
|---------|------|-------------|
| `just lint-commits` | gommitlint | Validate commit messages |
| `just lint-secrets` | gitleaks | Scan for secrets |
| `just lint-yaml` | yamlfmt | Lint YAML files |
| `just lint-markdown` | rumdl | Lint markdown files |
| `just lint-shell` | shellcheck | Lint shell scripts |
| `just lint-shell-fmt` | shfmt | Check shell formatting |
| `just lint-actions` | actionlint | Lint GitHub Actions |
| `just lint-license` | reuse | Check license compliance |
| `just lint-xml` | xmllint | Validate XML files |
| `just lint-java` | Maven | Run all Java linters |
| `just lint-java-checkstyle` | checkstyle | Java style checks |
| `just lint-java-pmd` | pmd | Java static analysis |
| `just lint-java-spotbugs` | spotbugs | Java bug detection |
| `just lint-java-fmt` | formatter | Check Java formatting |

#### Fix Commands

| Command | Description |
|---------|-------------|
| `just lint-yaml-fix` | Fix YAML formatting |
| `just lint-markdown-fix` | Fix markdown formatting |
| `just lint-shell-fmt-fix` | Fix shell formatting |
| `just lint-java-fmt-fix` | Fix Java formatting |

### Testing, Formatting and Checkstyle

Run all verification:

```shell
just verify
```

Or run Maven directly:

```shell
mvn clean verify
```

### Documentation

Generate Javadocs:

```shell
mvn javadoc:javadoc
```

View documentation in your browser:

```shell
<browser> target/reports/apidocs/index.html
```

### Pull Request Workflow

When submitting a PR, CI will automatically run several checks. To avoid surprises, run these checks locally first.

#### Running Code Quality Checks Locally

```shell
# Run all checks
just verify

# Or run linting only
just lint-all
```

#### Quality Check Details

- **Java Linting**: Checkstyle, PMD, SpotBugs
- **General Linting**: Shell, YAML, Markdown, GitHub Actions, XML
- **Security**: Secret scanning with gitleaks
- **License Compliance**: REUSE tool ensures proper copyright information
- **Commit Structure**: Conform checks commit messages for changelog generation

#### Handling Failed Checks

If any checks fail in the CI pipeline:

1. Review the CI error logs

2. Run checks locally to reproduce the issues:

   ```shell
   just lint-all
   ```

3. Auto-fix where possible:

   ```shell
   just lint-fix
   ```

4. Make necessary manual fixes

5. Update your Pull Request

6. Verify all checks pass in the updated PR

## The Release Workflow

Releases to Maven Central can be done via CI or locally.

### Prerequisites

1. **For CI releases**:
   - Push access to the repository (ability to push tags)
   - For production releases: A signing key listed in the committed signer
     allowlist (`.forge-ci/allowed_gpg_keys.asc` for GPG or
     `.forge-ci/allowed_signers` for SSH); the release refuses a release
     request signed by any other key
   - For SNAPSHOT releases: Any contributor who can run workflows

2. **For local releases only**:
   - Valid GPG key pair for signing artifacts
   - GPG key uploaded to key servers (e.g., `keyserver.ubuntu.com`)
   - Maven Central credentials in settings.xml

### CI Release Process

1. **For SNAPSHOT releases**:

   Run the Release Snapshot Workflow by hand from the Actions tab, on the
   branch to snapshot. It needs no tag.

2. **For Production releases**:

   ```shell
   # Request the desired version with a signed release request tag
   git tag -s release-request/v1.0.0 -m 'Release v1.0.0'
   # Push the tag to trigger the CI workflow
   git push origin release-request/v1.0.0
   ```

   > **NOTE**: The requested version is set in the POM file, and the
   > workflow creates the tag `v1.0.0`.

3. **Monitor the workflow** in GitHub Actions to ensure successful completion.

   > **NOTE**: If the workflow refuses the release request signer, ask the
   > repository administrator to add your signing key to the signer allowlist.

### Local Release Process

1. **Configure settings.xml**:
   - Ensure `.mvn/settings.xml` contains your Maven Central username and token
   - Verify credentials are in the correct server section with the proper server ID
   - Make sure your GPG key is available in your environment

2. **Run the deploy command**:

   ```shell
   mvn deploy --settings .mvn/settings.xml -Pcentral-release
   ```

3. **Verify the release** in your Sonatype account or Maven Central.

### Troubleshooting

- For CI failures: Check the log of the failed job in GitHub Actions
- For authorization issues: Verify that the key you signed the release request
  tag with is in the signer allowlist
- For GPG problems: Ensure your key is correctly configured in your environment
