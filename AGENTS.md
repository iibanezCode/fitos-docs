# AGENTS.md

Repository-wide rules for coding agents working on FitOS.

Product discovery, scope, and design decisions live in `docs/`, `DESIGN.md`, and
`CONTEXT.md`. This file only holds working conventions that apply to every change.

## Commit conventions

Every commit follows [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):

```text
<type>(<scope>): <subject>

[optional body]

[optional footers]
```

### Type

One type per commit. Pick the type that matches the primary intent.

| Type | Use for |
| --- | --- |
| `feat` | User-visible behavior or a new capability. |
| `fix` | A bug fix in existing behavior. |
| `docs` | Documentation only, including this discovery dossier. |
| `refactor` | Code change with no behavior change. |
| `perf` | Performance improvement. |
| `test` | Tests only. |
| `build` | Build system, Docker, dependency manifests. |
| `ci` | CI configuration and automation. |
| `chore` | Housekeeping that is not product code or docs. |
| `style` | Formatting, whitespace, lint fixes with no logic change. |
| `revert` | Reverting a previous commit. |

### Scope

The scope is optional but preferred once code exists. Use one lowercase noun from this
list, and extend the list deliberately rather than inventing a scope per commit:

`api`, `web`, `db`, `auth`, `ai`, `imports`, `nav`, `infra`, `deps`, `docs`.

- `docs` scope for changes inside `docs/`, `DESIGN.md`, `CONTEXT.md`, or `README.md`.
- `deps` scope for dependency updates under `build` or `chore`.
- Omit the scope when the change is genuinely repo-wide.

### Subject

- Imperative mood: "add", "fix", "remove" — not "added" or "adds".
- Lowercase after the colon.
- No trailing period.
- The whole header stays within 72 characters.
- Say the outcome, not the file that was touched.

### Body

- Optional. Use it when the change needs context or a trade-off is not obvious.
- Leave one blank line after the subject.
- Wrap at 72 characters.
- Explain why, not what; the diff already shows what changed.

### Footers

- Reference decisions or issues: `Refs: D12`, `Closes #42`.
- Mark breaking changes with `!` after the type or scope and a `BREAKING CHANGE:` footer
  that states the old and new behavior.

```text
feat(api)!: rename nutrition target endpoint

BREAKING CHANGE: `/api/v1/targets` is now `/api/v1/nutrition/targets`.
Clients must update before the next release.
```

### Hygiene

- One logical change per commit. Do not mix formatting churn with behavior changes.
- Do not leave WIP or `fixup!` commits on `develop`; squash before publishing.
- Do not rewrite published history on `develop`.
- Keep `develop` published: a finished change is committed and pushed, not left dirty.
- A commit that only fixes its own previous commit belongs in that commit.

### Examples

```text
feat(imports): add Hevy CSV mapping preview
fix(auth): keep the session cookie on localhost
docs(nav): add navigation invariants for future screens
refactor(api): extract Open Food Facts client
test(imports): cover duplicate detection in the Hevy fixture
chore(deps): bump fastapi to 0.115
docs: settle the language contract
```

## FitOS delivery process

Use the shared DSDD instructions in [docs/dsdd.md](docs/dsdd.md).
Operational infrastructure belongs to the sibling `fitos-infra` repository.
Register the current behavior in `specs/` and agreed changes in `propose/`.
Each affected implementation repository owns a plan for its portion of a feature.

# FitOS documentation

Read `AGENTS.md` and `docs/dsdd.md` for the shared FitOS instructions.
