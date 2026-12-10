# Naming Standard for Scripts and Automation

Inspired by PowerShell's verb-noun discipline

---

## Requirements Language

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when, they appear in all capitals, as shown here.

This document follows those RFCs. A keyword in capitals states a requirement. The same word in lowercase has its ordinary English meaning and states no requirement, so this document avoids lowercase forms of these words. Changes to this document MUST keep to these conventions.

---

## Purpose

Establish a consistent, predictable naming convention for:

- Ansible playbooks (`*.yml`)
- Ansible roles
- Major automation entry points
- Markdown documentation files (`*.md`)
- Python scripts (`*.py`)
- Shell scripts (`*.sh`)

Goals:

- Avoid naming debates in merge requests
- Encourage architectural clarity
- Improve readability
- Make intent obvious from file names
- Reduce review friction

This document is a living standard and evolves over time (see section 11).

---

## 1. Shell Script Naming Convention

### Format: verb-noun.sh

Shell scripts perform actions. Their names start with an approved verb and describe the primary target or outcome.

Examples:

- `bootstrap-environment.sh`
- `build-image.sh`
- `cleanup-logs.sh`
- `configure-network.sh`
- `deploy-application.sh`
- `migrate-database.sh`
- `rotate-credentials.sh`
- `sync-repository.sh`
- `test-connectivity.sh`
- `validate-config.sh`

#### Shell script rules

- Names MUST be lowercase.
- Names MUST be hyphen-separated.
- Names MUST start with an approved verb (see section 6).
- Names MUST NOT be generic, such as `main.sh`, `run.sh` or `script.sh`.
- Each script SHOULD have a single responsibility.

---

## 2. Python Script Naming Convention

### Format: verb-noun.py

Python scripts perform actions. Their names start with an approved verb and describe the primary target or outcome.

Examples:

- `build-package.py`
- `cleanup-cache.py`
- `configure-settings.py`
- `create-user.py`
- `deploy-service.py`
- `migrate-schema.py`
- `sync-data.py`
- `test-endpoints.py`
- `update-inventory.py`
- `validate-release.py`

#### Python script rules

- Names MUST be lowercase.
- Names MUST be hyphen-separated.
- Names MUST start with an approved verb (see section 6).
- Names MUST NOT be generic, such as `main.py`, `run.py` or `script.py`.
- Each script SHOULD have a single responsibility.

#### Exceptions (Automatically Skipped)

The following Python files are exempt from the naming convention:

- Build and cache directories: `__pycache__/`, `build/`, `dist/`, `.pytest_cache/`, `site-packages/`, `.tox/`
- Custom ansible-lint rules: files under `lint-rules/`, which ansible-lint imports as modules
- Framework and configuration files: `asgi.py`, `conftest.py`, `manage.py`, `setup.py`, `wsgi.py`
- Package files: `__init__.py`, `__main__.py`
- Test files following pytest/unittest conventions: `*_test.py`, `test_*.py`
- Virtual environments and dependencies: `env/`, `node_modules/`, `.venv/`, `venv/`

---

## 3. Ansible Playbook Naming Convention

### Format: verb-noun.yml

Playbooks orchestrate actions. Their names start with an approved verb and describe the primary target or outcome.

Examples:

- `apply-stig.yml`
- `bootstrap-host.yml`
- `build-image.yml`
- `cleanup-artifacts.yml`
- `configure-network.yml`
- `deploy-agent.yml`
- `publish-vhd.yml`
- `rotate-secrets.yml`
- `sync-repository.yml`
- `validate-release.yml`

#### Playbook rules

- Names MUST be lowercase.
- Names MUST be hyphen-separated.
- Names MUST start with an approved verb (see section 6).
- Names MUST NOT be generic, such as `main.yml`, `run.yml` or `test.yml`.
- Playbooks MUST live in a `playbooks/` directory; the `ORG001` rule checks only files there.
- Each playbook SHOULD have a single responsibility.

---

## 4. Ansible Role Naming Convention

### Format: lowercase_with_underscores

Roles represent reusable capabilities, not actions.

Examples:

- `azure_publish`
- `fips_kernel`
- `image_build`
- `package_install`
- `release_validation`
- `stig_hardening`
- `system_configuration`
- `vault_auth`

#### Role rules

- Names MUST be lowercase.
- Names MUST use underscores as separators.
- Names MUST NOT contain hyphens.
- Names SHOULD be noun or capability oriented.
- Names SHOULD stay stable once published, because roles become internal APIs.

Why underscores?

- Aligns with ansible-lint expectations
- Matches Python identifier rules
- Required for collection compatibility

---

## 5. Documentation File Naming Convention

### Format: UPPERCASE-NAME.md

Markdown files use an all-uppercase base name and a lowercase `.md` extension, so documentation stands out from code in a directory listing.

Examples:

- `CHANGELOG.md`
- `CONTRIBUTING.md`
- `NAMING-STANDARD.md`
- `README.md`
- `SECURITY.md`

#### Documentation file rules

- Base names MUST be all uppercase: letters, digits and hyphens.
- Base names MUST be hyphen-separated when they contain more than one word.
- The extension MUST be lowercase `.md`.
- Each topic SHOULD live in exactly one file; duplicate copies of a document MUST NOT be kept.
- Documents that apply to the whole repository SHOULD live in the repository root; documents about one component SHOULD live in that component's directory.

These names are invalid: `naming_standard.md`, `Contributing.md`, `README.MD`, `naming-standard.md`.

---

## 6. Approved Verb List (All Scripts)

Every script (shell, Python, and Ansible playbooks) MUST start with a verb from this list.

**Source of truth:** [`pre-commit/tools/approved-verbs.yml`](pre-commit/tools/approved-verbs.yml). If this list and that file disagree, the file wins.

### Core Verbs

- apply
- audit
- bootstrap
- build
- cleanup
- configure
- create
- deploy
- destroy
- disable
- enable
- harden
- initialize
- install
- migrate
- promote
- publish
- register
- remove
- rotate
- sync
- test
- update
- upgrade
- validate
- verify

### Avoid

Generic verbs that do not convey clear intent; these MUST NOT be used:

- do
- fix
- run

Nouns and adjectives often misused as the first word of a name; these MUST NOT be used, because a name starts with a verb:

- misc
- stuff
- temp

A new verb MUST be proposed and documented before use (see section 11).

---

## 7. Approved Noun Examples

Nouns SHOULD reflect infrastructure objects, outcomes, or domains. These lists are examples, not limits.

### Infrastructure

- ami
- artifact
- cluster
- container
- firewall
- host
- image
- kernel
- network
- package
- repository
- service
- vhd
- vm

### Process / Lifecycle

- bootstrap
- build
- deployment
- promotion
- registration
- release
- validation

### Security

- audit
- baseline
- compliance
- credentials
- fips
- policy
- secrets
- stig

Combined clearly:

- apply-stig
- build-image
- publish-vhd
- register-image
- rotate-secrets
- validate-release

---

## 8. Design Philosophy

**Scripts (Shell/Python/Playbooks) = Actions**
**Roles = Capabilities**

If it sounds like something you *do*, it is a script.

If it sounds like something you *have* or *provide*, it is probably a role.

Examples:

| Type | Example |
| --- | --- |
| Ansible playbook | `apply-stig.yml` |
| Ansible role | `stig_hardening` |
| Python script | `validate-config.py` |
| Shell script | `deploy-application.sh` |

---

### Cross-Language Consistency

When the same operation exists in more than one language, each version SHOULD use the same verb-noun combination:

- `build-image.py` (Python)
- `build-image.sh` (shell)
- `build-image.yml` (Ansible)

This makes it clear they serve similar purposes and improves discoverability.

---

## 9. Quick Review Checklist

When reviewing a merge request:

**Ansible Playbook (.yml):**

- Does it follow verb-noun.yml?
- Is it in a `playbooks/` directory?
- Is it lowercase and hyphen-separated?
- Is the noun precise?
- Is the verb on the approved list?

**Ansible Role:**

- Is it capability-oriented?
- Is it lowercase_with_underscores?
- Would this name make sense inside a collection?

**Markdown File (.md):**

- Does it live in the right place: the repository root, or the component it documents?
- Is the base name all uppercase and hyphen-separated?
- Is the extension lowercase `.md`?
- Is it the only copy of this document?

**Python Script (.py):**

- Does it follow verb-noun.py?
- Is it a special file that is skipped? (`__init__.py`, `setup.py`, and so on)
- Is it lowercase and hyphen-separated?
- Is the noun precise?
- Is the verb on the approved list?

**Shell Script (.sh):**

- Does it follow verb-noun.sh?
- Is it lowercase and hyphen-separated?
- Is the noun precise?
- Is the verb on the approved list?

---

## 10. Enforcement

This naming standard is enforced via pre-commit hooks:

- **Ansible playbooks:** custom ansible-lint rule (`ORG001`)
- **Python scripts:** `validate-python-naming.py`
- **Shell scripts:** `validate-shell-naming.py`

No hook checks Markdown file names (section 5) or Ansible role names (section 4) yet; reviewers MUST check them.

All validators read the same source of truth: `pre-commit/tools/approved-verbs.yml`.

The hook configuration lives at `pre-commit/.pre-commit-config.yaml`. Commands MUST be run from the repository root and MUST pass the configuration with `-c`:

```bash
# Run all naming checks
pre-commit run -c pre-commit/.pre-commit-config.yaml ansible-lint --all-files
pre-commit run -c pre-commit/.pre-commit-config.yaml python-naming --all-files
pre-commit run -c pre-commit/.pre-commit-config.yaml shell-naming --all-files

# Or run all pre-commit hooks
pre-commit run -c pre-commit/.pre-commit-config.yaml --all-files
```

---

## 11. Living Standard

This document is intentionally opinionated but flexible.

Changes to approved verbs or patterns MUST be:

1. Proposed in a merge request
2. Reviewed
3. Documented in this standard and in `pre-commit/tools/approved-verbs.yml`

Consistency over preference.

Clarity over ego.
