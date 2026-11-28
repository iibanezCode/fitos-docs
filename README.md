# FitOS documentation

FitOS is a self-hosted fitness and nutrition workspace for people whose training and
nutrition history is split across apps. The MVP combines training logging, deterministic
nutrition tracking, imports with provenance, a supervised AI assistant, progress
analysis, and scoped collaboration with trainers and nutritionists.

## Status

Discovery and product definition are complete. This repository contains the product
dossier, surface content models, design system, and technical plan. Use the local
development instructions to verify the initial backend and web scaffolds together.
The training vertical slice follows the environment setup.

## Repositories

| Repository | Responsibility |
| --- | --- |
| `fitos-docs` | Product documentation, architecture decisions, feature specifications, and integrated local development setup. |
| `fitos-backend` | FastAPI, the persistence model, migrations, backend tests, and the OpenAPI contract. |
| `fitos-web` | Next.js, the user interface, the API client, and web tests. |
| `delta-sdd-multirepo` | Reusable spec-driven development workflow, tooling, and adapters for AI agents. |

See the [repository layout decision](docs/adr/0001-multirepo-layout.md) for how the
repositories fit together.

## Stack

- FastAPI + PostgreSQL backend
- Next.js frontend
- Docker Compose for local development and demos
- MinIO for private files, Mailpit for local email
- Provider-agnostic AI adapter with DevExpert Inference as the documented reference

## Local development

See [Local development](docs/local-development.md) to build the stack and verify
that the Next.js web app can reach FastAPI.

## Start here

| Document | What it covers |
| --- | --- |
| [`docs/build-brief.md`](docs/build-brief.md) | Product thesis, users, scope, and success criteria |
| [`docs/mvp-scope.md`](docs/mvp-scope.md) | Epics, delivery sequence, validation, descope order |
| [`docs/proposal-backlog.md`](docs/proposal-backlog.md) | Agreed scope for the first delivery and topics for later DSDD proposals |
| [`docs/domain-model.md`](docs/domain-model.md) | Entities, lifecycles, commercial and social layers |
| [`docs/user-and-access-model.md`](docs/user-and-access-model.md) | Roles, plans, privacy matrix, permissions |
| [`docs/technical-discovery.md`](docs/technical-discovery.md) | Architecture, storage, auth, AI boundary, tests |
| [`docs/information-architecture.md`](docs/information-architecture.md) | Tabs, routes, navigation invariants |
| [`docs/risks-and-release-blockers.md`](docs/risks-and-release-blockers.md) | Risks, release blockers, remaining research |
| [`docs/release-readiness.md`](docs/release-readiness.md) | Pre-release GDPR and security checklists |
| [`DESIGN.md`](DESIGN.md) | Mineral Wellness visual contract |
| [`CONTEXT.md`](CONTEXT.md) | Glossary and rejected terms |

Surface content models live in `docs/hoy-dashboard.md`, `docs/entreno-tab.md`,
`docs/nutricion-tab.md`, `docs/progreso-tab.md`, `docs/professional-tabs.md`, and
`docs/member-global-surfaces.md`. AI reference material is under `docs/ai/`.

## Inputs

`input_discovery/` keeps the original dossier and the Stitch reference screens that
informed the design direction. Their clinical persona, telemetry, and security claims
are mock content and do not define product scope.

## Conventions

- Project documents are written in English.
- Product UI is Spanish-first and i18n-ready.
- Canonical units are metric (kg, cm, km, kcal, grams); weight and volume can be shown
  in kg or lb.
- The local Docker Compose environment is the acceptance and demo environment.
- Pricing and real billing are post-MVP; plans and entitlements are seeded.

See [Delta SDD Multirepo in FitOS](docs/dsdd.md) for the shared workflow.
