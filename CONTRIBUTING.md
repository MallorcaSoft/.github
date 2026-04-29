# Contributing to HMS

All MallorcaSoft/HMS repositories follow a single set of coding standards.

## Full reference

**[HMS Coding Standards](https://github.com/MallorcaSoft/hms-pms/blob/19.0/HMS_CODING_STANDARDS.md)** — canonical document covering:
- Module naming & namespace prefixes
- License strategy (OPL-1 vs LGPL-3)
- Python / ORM rules and forbidden patterns
- PCI / security rules (card data, KMS)
- IOT bridge pattern and timeout constants
- XML / XPath conventions
- JavaScript / OWL component structure
- Controller rules (`type="jsonrpc"`, `csrf=False`)
- Migration script conventions
- Test tags and structure
- Commit convention
- Pre-commit toolchain

## Quick rules

| Rule | Value |
|---|---|
| Language | English — all code, strings, commits |
| Branch | Work on `19.0` — never push directly, open a PR |
| PR | Requires 1 approving review |
| Commit format | `[module_name] type(scope): description [TICKET-XXX]` |
| License | `OPL-1` if no OCA deps · `LGPL-3` if any OCA dep |
| JS files | `.esm.js` always — never `.js` |
| Controllers | `type="jsonrpc"` — not `type="json"` |
| Tests | `@tagged("hms", "<domain>")` on every class |
| pre-commit | Must pass before pushing |

## Pre-commit setup

```bash
pip install pre-commit detect-secrets
pre-commit install
detect-secrets scan > .secrets.baseline
```

## Questions?

Open an issue or ask in the team Slack channel.
