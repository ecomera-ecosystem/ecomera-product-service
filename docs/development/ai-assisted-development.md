# AI-assisted development

`AGENTS.md` is the shared, repository-specific guide for Codex and other coding agents. Skills are focused workflows stored at `.agents/skills/<skill-name>/SKILL.md`; YAML `name` and `description` let Codex match Skills to tasks. Contributors may invoke a Skill explicitly when supported by their Codex interface.

Create Skills for recurring product-service workflows only, keep them self-contained, and avoid duplicating `AGENTS.md`. Validate frontmatter with the Agent Skills validator when available. Keep instructions aligned with code, Liquibase, API, and test conventions; distinguish configured integration clients from external services confirmed available.

Give Codex acceptance criteria and constraints, have it inspect before cross-layer changes, and review its focused diff and actual verification results. Commit, push, merge, or deploy only with explicit authorization.
