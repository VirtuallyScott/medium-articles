# Custom Ansible Lint Rules

This directory contains custom ansible-lint rules for enforcing organizational standards.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when, they appear in all capitals, as shown here.

## Rules

### ORG001: Playbook Naming Convention

Enforces the `verb-noun.yml` naming pattern for Ansible playbooks.

**Requirements:**

- Names MUST follow the verb-noun pattern.
- Names MUST be lowercase.
- Names MUST start with an approved verb (see `tools/approved-verbs.yml`).
- Names MUST use hyphens as separators, not underscores.
- Files MUST have a `.yml` or `.yaml` extension.
- Playbooks MUST live in a `playbooks/` directory; the rule checks only files there.

**Valid Examples:**

```text
✓ build-image.yml
✓ configure-network.yml
✓ deploy-application.yml
✓ rotate-secrets.yml
✓ validate-release.yml
```

**Invalid Examples:**

```text
✗ BuildImage.yml          # Not lowercase
✗ deploy_app.yml          # Uses underscores instead of hyphens
✗ do-things.yml           # 'do' is not an approved verb
✗ main.yml                # Doesn't follow verb-noun pattern
✗ run-stuff.yml           # 'run' is not an approved verb
```

## Approved Verbs

The source of truth for approved verbs is maintained in:
**`tools/approved-verbs.yml`**

Current approved verbs (alphabetized):

- apply, audit, bootstrap, build, cleanup, configure, create, deploy, destroy
- disable, enable, harden, initialize, install, migrate, promote, publish
- register, remove, rotate, sync, test, update, upgrade, validate, verify

## Usage

ansible-lint loads these rules through `rulesdir` in `pre-commit/.ansible-lint`:

```yaml
rulesdir:
  - tools/lint-rules/
```

Run manually from the `pre-commit/` directory, so ansible-lint finds that configuration:

```bash
ansible-lint ansible/
```

Run via pre-commit from the repository root:

```bash
pre-commit run -c pre-commit/.pre-commit-config.yaml ansible-lint --all-files
```

## Adding New Verbs

Follow the steps in [tools/README.md](../README.md#adding-new-approved-verbs). In short:

1. The verb MUST be added to `tools/approved-verbs.yml` in alphabetical order.
2. The decision MUST be documented, with a link to the merge request or issue.
3. The hardcoded fallback list in `playbook_naming.py` MUST be updated to match.

The rule picks up changes to the YAML file automatically.

## File Structure

```text
tools/
├── approved-verbs.yml           # Source of truth for approved verbs
├── lint-rules/
│   ├── __init__.py              # Module initialization
│   ├── playbook_naming.py       # ORG001 rule implementation
│   └── README.md                # This file
```

## Adding New Rules

To add a new custom rule:

1. Create a new Python file in this directory (for example `role_naming.py`).
2. Import and extend `AnsibleLintRule`.
3. Assign a unique ID (for example `ORG002`).
4. Export it in `__init__.py`.
5. Document it in this README.

## Testing Rules

From the `pre-commit/` directory, create a badly named playbook and lint it:

```bash
mkdir -p ansible/playbooks
printf -- '---\n- name: Test\n  hosts: all\n  tasks: []\n' > ansible/playbooks/run-stuff.yml
ansible-lint ansible/playbooks/run-stuff.yml
# Expected: an ORG001 violation for the unapproved verb 'run'
rm ansible/playbooks/run-stuff.yml
```

## References

- [Ansible Lint Documentation](https://ansible.readthedocs.io/projects/lint/)
- [Custom Rules Guide](https://ansible.readthedocs.io/projects/lint/rules/custom/)
- Internal naming standard: [NAMING-STANDARD.md](../../../NAMING-STANDARD.md)
