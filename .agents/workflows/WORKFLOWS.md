# Task workflows

Choose the minimum appropriate workflow. Each stage uses only the named skills that are installed, relevant, and supported by the environment. Follow existing AGENTS.md and project rules.

| Task | Flow |
|---|---|
| Simple change | inspect → edit → verify |
| New feature | clarify with brainstorming OR grill-with-docs → writing-plans when complexity warrants → implement → test-driven-development as appropriate → verification-before-completion |
| UI research only | ui-research → comparison → recommendation; no implementation |
| UI redesign | ui-research if needed → frontend-design → emil-design-eng where appropriate → approved implementation → break-ui/web-design-guidelines → browser QA |
| Bug | systematic-debugging → reproduce → focused fix → regression test → verification-before-completion |
| Architecture | codebase-design OR architecture-patterns → identify tradeoffs → approved refactor plan → tests |
| API and data | api-design-principles → auth-implementation-patterns if relevant → PostgreSQL skill only for PostgreSQL → contract tests |
| Mobile | mobile-native when appropriate → touch/viewport review → accessibility |
| Review | inspect diff and acceptance criteria → requesting-code-review if supported/authorized → verification |
| Handoff | sessions/HANDOFF-TEMPLATE.md when requested; no automatic publishing |

Ask before nontrivial migrations, irreversible actions or expanded scope. Never claim a skill, test, or browser check ran unless it did.
