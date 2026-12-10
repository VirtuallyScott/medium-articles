# Contributing

Thanks for contributing. This project enforces naming and linting standards with pre-commit hooks. Read this guide before opening a merge request, so your changes pass on the first try.

The full naming rules live in [NAMING-STANDARD.md](NAMING-STANDARD.md). This guide covers what contributors use day to day.

---

## Requirements language

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when, they appear in all capitals, as shown here.

This document follows those RFCs. A keyword in capitals states a requirement. The same word in lowercase has its ordinary English meaning and states no requirement, so this document avoids lowercase forms of these words. In short:

| Keyword | Meaning |
| --- | --- |
| MAY / OPTIONAL | Left to the contributor's discretion |
| MUST / REQUIRED / SHALL | Absolute requirement |
| MUST NOT / SHALL NOT | Absolute prohibition |
| SHOULD / RECOMMENDED | Expected, unless a valid reason exists to do otherwise; the reason SHOULD be stated in the merge request |
| SHOULD NOT / NOT RECOMMENDED | Discouraged, unless a valid reason exists; the reason SHOULD be stated in the merge request |

Changes to this document MUST keep to these conventions.

---

## 1. Set up your environment

Contributors MUST install the tools the hooks call:

```bash
# macOS
brew install ansible-lint pre-commit ruff shellcheck

# or with pip
pip install ansible-core ansible-lint pre-commit ruff
```

The naming validators use PyYAML. When they run through pre-commit, pre-commit installs PyYAML for them. Installing it yourself (`pip install pyyaml`) is OPTIONAL and only matters when you run the validators by hand. Without it they still run, but they fall back to a built-in copy of the verb list and print a warning.

### Running the hooks

The hook config lives at `pre-commit/.pre-commit-config.yaml`, not at the repository root. Its paths are relative to the root, so every command MUST be run **from the repository root** with the config passed through `-c`:

```bash
# Install the git hook so the checks run on every commit (RECOMMENDED)
pre-commit install -c pre-commit/.pre-commit-config.yaml

# Run all hooks against every file
pre-commit run -c pre-commit/.pre-commit-config.yaml --all-files

# Run a single hook
pre-commit run -c pre-commit/.pre-commit-config.yaml shell-naming --all-files
```

| Hook ID | What it checks |
| --- | --- |
| `ansible-lint` | Ansible playbooks, including the custom naming rule `ORG001` |
| `python-lint` | Python code with pylint and ruff (and flake8 if installed) |
| `python-naming` | Python file names follow `verb-noun.py` |
| `shell-naming` | Shell script names follow `verb-noun.sh` |
| `shellcheck` | Shell script correctness |

Pre-commit also runs the standard checks for trailing whitespace, end-of-file newlines, valid YAML/TOML and mixed line endings.

Contributors MUST NOT bypass the hooks with `--no-verify`. A hook that is wrong SHOULD be fixed in a separate change.

---

## 2. Naming scripts

Every script is an **action**, so its name starts with a verb: `verb-noun.ext`.

| Type | Pattern | Example |
| --- | --- | --- |
| Ansible playbook | `verb-noun.yml` | `apply-stig.yml` |
| Ansible role | `noun_capability` | `stig_hardening` |
| Python script | `verb-noun.py` | `validate-config.py` |
| Shell script | `verb-noun.sh` | `deploy-application.sh` |

Scripts and playbooks:

- MUST use **hyphens only** as separators: `build-image.sh`, not `build_image.sh` or `buildImage.sh`.
- MUST use **lowercase only**: letters, digits and hyphens.
- MUST **start with an approved verb** from [tools/approved-verbs.yml](pre-commit/tools/approved-verbs.yml).
- MUST NOT use **generic names** such as `main.sh`, `run.py`, `script.sh` or `test.yml`.
- SHOULD do **one job per file**. If the name calls for "and", split the script.
- SHOULD use a **precise noun**. `rotate-credentials.sh` beats `rotate-things.sh`.

The same operation in different languages SHOULD use the same verb-noun pair: `build-image.sh`, `build-image.py`, `build-image.yml`.

### Files the Python validator skips

These files are exempt from the Python naming rule:

- `asgi.py`, `conftest.py`, `__init__.py`, `__main__.py`, `manage.py`, `setup.py`, `wsgi.py`
- Files under `__pycache__/`, `build/`, `dist/`, `env/`, `lint-rules/`, `node_modules/`, `.pytest_cache/`, `site-packages/`, `.tox/`, `.venv/` or `venv/`
- Test files: `*_test.py` and `test_*.py`

### Markdown files

Markdown file names:

- MUST use an all-uppercase base name, hyphen-separated when it has more than one word: `CONTRIBUTING.md`, `NAMING-STANDARD.md`, `README.md`.
- MUST use a lowercase `.md` extension: `README.md`, not `README.MD`.
- MUST NOT exist in more than one copy. Keep one file and link to it.

Documents that apply to the whole repository SHOULD live in the repository root. Documents about one component SHOULD live in that component's directory.

### Ansible roles

A role is a **capability**, not an action. Role names:

- MUST use lowercase letters and underscores; they MUST NOT contain hyphens, because Ansible collections forbid them.
- SHOULD be a noun or capability: `stig_hardening`, `vault_auth`.
- SHOULD stay stable once published, because other code depends on them.

> If it sounds like something you *do*, it is a script. If it sounds like something you *have* or *provide*, it is a role.

---

## 3. Choosing a verb

The approved verbs are listed in [tools/approved-verbs.yml](pre-commit/tools/approved-verbs.yml). That file is the single source of truth: all three validators read it.

The file also lists words to avoid, in two groups:

| List | Words | Why to avoid them |
| --- | --- | --- |
| `avoid_nouns_and_adjectives` | `misc`, `stuff`, `temp` | Not verbs at all, so they can never satisfy verb-noun |
| `avoid_verbs` | `do`, `fix`, `run` | Real verbs, but too vague to say what the script does |

The validators reject any first word that is not an approved verb. The avoid lists only document common mistakes.

### Adding a verb

1. The merge request MUST explain why no existing verb fits.
2. The verb MUST be added to `approved_verbs` in **alphabetical order**.
3. The verb lists in [NAMING-STANDARD.md](NAMING-STANDARD.md) and [tools/README.md](pre-commit/tools/README.md) MUST be updated to match.
4. The hardcoded fallback copies of the verb list MUST be kept in step with the YAML file. They live in [tools/validate-python-naming.py](pre-commit/tools/validate-python-naming.py), [tools/validate-shell-naming.py](pre-commit/tools/validate-shell-naming.py) and [tools/lint-rules/playbook_naming.py](pre-commit/tools/lint-rules/playbook_naming.py), and are used only when PyYAML is missing.
5. Adding a word to an avoid list is OPTIONAL. If you add one, verbs go under `avoid_verbs`, and nouns and adjectives go under `avoid_nouns_and_adjectives`.

The validators pick up changes to the YAML file automatically.

---

## 4. Naming directories

Directory names:

- MUST be lowercase.
- MUST be hyphen-separated, such as `lint-rules/`, except in these cases, which MUST use underscores:
  - Ansible role directories, which follow the role naming rule: `roles/stig_hardening/`
  - Python packages that other code imports, because Python identifiers cannot contain hyphens
- MUST NOT be catch-alls such as `misc/`, `old/`, `stuff/`, `temp/` or `tmp/`. Put files where they belong, or delete them.
- SHOULD be nouns naming what they hold, such as `playbooks/`, `roles/` or `tools/`. Directories are not actions, so they do not take a verb.

Playbooks MUST live under an `ansible/playbooks/` directory. The `ORG001` rule checks only files inside a `playbooks` directory, so a playbook anywhere else escapes the naming check.

---

## 5. Keeping lists in alphabetical order

A list whose order carries no meaning MUST be sorted alphabetically. Sorted lists are easier to scan, show duplicates at once, and avoid merge conflicts from everyone appending to the end.

This includes:

- Exclusion and skip lists, such as `exclude_paths` in `pre-commit/.ansible-lint` and the skip sets in the validators
- Lists of examples, file names and tools in documentation
- The verb, avoid and noun lists in `approved-verbs.yml` and the docs

A list whose order matters MUST NOT be sorted. This includes:

- Ansible tasks, handlers and plays
- Hooks in `.pre-commit-config.yaml`, which run in the order listed
- Numbered steps in a procedure
- Search paths such as `rulesdir`

Sort case-insensitively, ignoring a leading `.`, `_` or `*`: `__pycache__/`, `build/`, `.venv/`, `venv/`.

When unsure, ask: "Would sorting this list change behavior or meaning?" If not, sort it.

---

## 6. Code style

### Python

- pylint and ruff MUST pass with `pre-commit/.pylintrc` and `pre-commit/.flake8`.
- A suppressed warning MUST be suppressed inline, with a reason, for example `# pylint: disable=import-outside-toplevel`. File-wide suppressions MUST NOT be used.

### Shell

- ShellCheck MUST pass.
- Scripts SHOULD start with `#!/usr/bin/env bash` and `set -euo pipefail`.

### YAML

- Files SHOULD start with `---`, indent with two spaces and end with a newline.

---

## 7. Commits and merge requests

Commit messages MUST use conventional-commit form. The body is OPTIONAL and, when present, SHOULD explain why the change was made.

```text
<type>: <short description>

<body explaining why, if any>
```

Types: `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `test`.

Before you open a merge request, confirm:

- [ ] Any new verb is added in alphabetical order, and every verb list is updated
- [ ] Every new script, playbook, role and directory follows the naming rules above
- [ ] Lists whose order does not matter are sorted
- [ ] `pre-commit run -c pre-commit/.pre-commit-config.yaml --all-files` passes
- [ ] The merge request description says what changed and why
