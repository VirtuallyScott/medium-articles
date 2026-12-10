# Pre-commit Tools

This directory contains linting and validation tools for enforcing organizational standards.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when, they appear in all capitals, as shown here.

The full rules are in [NAMING-STANDARD.md](../../NAMING-STANDARD.md) and [CONTRIBUTING.md](../../CONTRIBUTING.md).

---

## Files

### Ansible Tools

- **`lint-rules/`** - Custom ansible-lint rules directory
- **`validate-ansible.sh`** - Runs ansible-lint on Ansible playbooks

### Configuration

- **`approved-verbs.yml`** - Source of truth for approved verbs used in verb-noun naming conventions

### Python Script Tools

- **`validate-python-naming.py`** - Validates Python script naming conventions
- **`validate-python.sh`** - Runs Python linters (flake8, pylint, and ruff, whichever are installed)

### Shell Script Tools

- **`validate-shell-naming.py`** - Validates shell script naming conventions
- **`validate-shell.sh`** - Runs ShellCheck on all shell scripts

---

## Naming Conventions

All scripts (shell, Python, and Ansible) MUST follow the **verb-noun** naming pattern with an approved verb.

### Approved Verbs

See [`approved-verbs.yml`](approved-verbs.yml) for the source of truth.

Current approved verbs (alphabetized):

- apply, audit, bootstrap, build, cleanup, configure, create, deploy, destroy
- disable, enable, harden, initialize, install, migrate, promote, publish
- register, remove, rotate, sync, test, update, upgrade, validate, verify

**Nouns and adjectives to avoid:** misc (adjective), stuff (noun), temp (adjective)

**Verbs to avoid (too generic):** do, fix, run

---

## Ansible Playbooks

### Playbook requirements

- Names MUST follow the `verb-noun.yml` pattern.
- Names MUST be lowercase.
- Names MUST start with an approved verb.
- Names MUST use hyphens as separators, not underscores.
- Files MUST have a `.yml` or `.yaml` extension.
- Playbooks MUST live in a `playbooks/` directory; the rule checks only files there.

### Playbook valid examples

```yaml
✓ build-image.yml
✓ configure-network.yml
✓ deploy-application.yml
✓ rotate-secrets.yml
✓ validate-release.yml
```

### Playbook invalid examples

```yaml
✗ BuildImage.yml         # Not lowercase
✗ deploy_app.yml         # Uses underscores instead of hyphens
✗ do-things.yml          # 'do' is not an approved verb
✗ main.yml               # Doesn't follow verb-noun pattern
✗ run-stuff.yml          # 'run' is not an approved verb
```

### Playbook manual validation

Run from the `pre-commit/` directory, so ansible-lint finds `.ansible-lint` and loads the custom rules:

```bash
ansible-lint ansible/
```

---

## Python Scripts

### Python requirements

- Names MUST follow the `verb-noun.py` pattern.
- Names MUST be lowercase.
- Names MUST start with an approved verb.
- Names MUST use hyphens as separators, not underscores.
- Files MUST have a `.py` extension.

**Exceptions:** These files are skipped by naming validation (the full list is in [NAMING-STANDARD.md](../../NAMING-STANDARD.md)):

- `__init__.py`, `__main__.py` - Python package files
- `conftest.py`, `manage.py`, `setup.py` - Configuration files
- `*_test.py`, `test_*.py` - Test files
- Files in `build/`, `dist/`, `.venv/` and `venv/` directories

### Python valid examples

```python
✓ build-package.py
✓ create-user.py
✓ deploy-service.py
✓ migrate-database.py
✓ validate-config.py
```

### Python invalid examples

```python
✗ BuildPackage.py        # Not lowercase
✗ deploy_app.py          # Uses underscores instead of hyphens
✗ do-things.py           # 'do' is not an approved verb
✗ main.py                # Doesn't follow verb-noun pattern
✗ run-stuff.py           # 'run' is not an approved verb
```

### Python manual validation

Run from the `pre-commit/` directory:

```bash
# Check naming convention
python3 tools/validate-python-naming.py path/to/script.py

# Run Python linters
bash tools/validate-python.sh
```

---

## Shell Scripts

### Shell requirements

- Names MUST follow the `verb-noun.sh` pattern.
- Names MUST be lowercase.
- Names MUST start with an approved verb.
- Names MUST use hyphens as separators, not underscores.
- Files MUST have a `.sh` extension.

### Shell valid examples

```bash
✓ build-image.sh
✓ configure-network.sh
✓ deploy-application.sh
✓ rotate-secrets.sh
✓ validate-release.sh
```

### Shell invalid examples

```bash
✗ BuildImage.sh          # Not lowercase
✗ deploy_app.sh          # Uses underscores instead of hyphens
✗ do-things.sh           # 'do' is not an approved verb
✗ main.sh                # Doesn't follow verb-noun pattern
✗ run-stuff.sh           # 'run' is not an approved verb
```

### Shell manual validation

Run from the `pre-commit/` directory:

```bash
# Check naming convention
python3 tools/validate-shell-naming.py path/to/script.sh

# Run ShellCheck
bash tools/validate-shell.sh
```

---

## Pre-commit Integration

The hook configuration lives at `pre-commit/.pre-commit-config.yaml`. Commands MUST be run from the repository root and MUST pass the configuration with `-c`.

Installing the git hook is RECOMMENDED:

```bash
pre-commit install -c pre-commit/.pre-commit-config.yaml
```

Run all checks:

```bash
pre-commit run -c pre-commit/.pre-commit-config.yaml --all-files
```

Run specific checks:

```bash
# Ansible
pre-commit run -c pre-commit/.pre-commit-config.yaml ansible-lint --all-files

# Python scripts
pre-commit run -c pre-commit/.pre-commit-config.yaml python-lint --all-files
pre-commit run -c pre-commit/.pre-commit-config.yaml python-naming --all-files

# Shell scripts
pre-commit run -c pre-commit/.pre-commit-config.yaml shell-naming --all-files
pre-commit run -c pre-commit/.pre-commit-config.yaml shellcheck --all-files
```

---

## Adding New Approved Verbs

1. The merge request MUST explain why no existing verb fits.
2. The verb MUST be added to `approved_verbs:` in `tools/approved-verbs.yml`, in alphabetical order.
3. The verb lists in this file and in [NAMING-STANDARD.md](../../NAMING-STANDARD.md) MUST be updated to match.
4. The hardcoded fallback lists in `validate-python-naming.py`, `validate-shell-naming.py` and `lint-rules/playbook_naming.py` MUST be updated to match.
5. Documenting rejected words is OPTIONAL: real but vague verbs go under `avoid_verbs:`, nouns and adjectives under `avoid_nouns_and_adjectives:`.

All validators pick up changes to the YAML file automatically.

Example:

```yaml
approved_verbs:
  - apply
  - audit
  - backup  # <-- New verb added
  - bootstrap
  # ... rest of verbs
```

---

## Installation

### Required Tools

**For Ansible:**

```bash
pip install ansible-lint ansible-core
# or
brew install ansible-lint
```

**For Pre-commit:**

```bash
pip install pre-commit
# or
brew install pre-commit
```

**For Python** (at least one linter MUST be installed):

```bash
pip install flake8
pip install pylint
pip install ruff
# or
brew install ruff
```

**For Shell Scripts:**

```bash
# macOS
brew install shellcheck

# Linux
apt-get install shellcheck  # Debian/Ubuntu
yum install shellcheck      # RHEL/CentOS
```

### Python Dependencies

The naming validators read `approved-verbs.yml` with PyYAML. Through pre-commit, PyYAML is installed automatically. Installing it yourself is OPTIONAL and only matters for manual runs:

```bash
pip install pyyaml
```

Without PyYAML the validators still run, but they use a built-in copy of the verb list and print a warning.

---

## Philosophy

This naming convention follows the **PowerShell verb-noun discipline**, which:

- Enables autocomplete-friendly organization
- Improves discoverability
- Maintains consistency across teams
- Makes intent clear from the file name
- Prevents vague names like "run-stuff" or "misc-things"

By enforcing approved verbs, we ensure:

- **Clarity**: Scripts have specific, well-defined purposes
- **Consistency**: Similar actions use similar verbs across the codebase
- **Maintainability**: New team members can quickly understand what scripts do
- **Quality**: Avoiding vague verbs forces better design decisions
