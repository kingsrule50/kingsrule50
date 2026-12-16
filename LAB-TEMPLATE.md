# Reusable Lab Template

[Back to portfolio](README.md) · [Roadmap](LAB-ROADMAP.md)

Copy this structure into a new lab repository. Replace placeholders with verified facts; do not mark tests passed before execution.

## 1. Overview
- Lab ID / title / status:
- Objective and role relevance:
- Personal lab or authorized organizational work:
- Existing projects reused:
- Architecture and scope:

## 2. Prerequisites and safeguards
- Required modules, versions, licenses and estimated costs:
- Authorized tenant/subscription and explicit resource IDs:
- Dedicated test identities, groups, sites or resource groups:
- Verify connected identity and context before any write; a verified domain alone is not an isolation boundary.
- Use least privilege, read-only discovery, explicit allowlists and supported dry-run mechanisms. No unapproved tenant-wide changes. Stop on scope mismatch.
- Record baseline and rollback procedure before implementation.

## 3. Implementation phases
| Phase | Objective | Commands / actions | Expected result | Evidence |
| --- | --- | --- | --- | --- |
| 01 | Discovery and preflight | TBD | TBD | TBD |
| 02 | Scoped configuration | TBD | TBD | TBD |
| 03 | Positive and negative testing | TBD | TBD | TBD |
| 04 | Troubleshooting and validation | TBD | TBD | TBD |
| 05 | Rollback and cleanup | TBD | TBD | TBD |

Prefer PowerShell; use GUI steps where required. Document actual command outputs and errors, with sensitive values removed.

## 4. Findings and troubleshooting
| Finding | Observed behavior | Cause (verified or hypothesis) | Remediation | Retest |
| --- | --- | --- | --- | --- |

## 5. Rollback
Restore only resources changed by this lab. Verify baseline restoration, removal of temporary permissions, and cost cleanup. Never delete shared resources simply because they appear in discovery.

## 6. Repository structure
```text
README.md
architecture/
docs/
scripts/
config/
tests/
evidence/
screenshots/
rollback/
.gitignore
```

## 7. Publication checklist
- [ ] Scope, architecture and prerequisites documented
- [ ] Commands and validation reproducible
- [ ] Actual test results and limitations documented
- [ ] Screenshots and evidence sanitized
- [ ] No secrets, tokens, personal data, confidential organizational content or private exports committed
- [ ] Git history checked for sensitive content
- [ ] Rollback verified or limitation disclosed
- [ ] README linked in the portfolio and tracker updated
- [ ] Interview talking points prepared

Choose a license only when authorized to distribute the content.
