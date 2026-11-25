# 0001 · Use separate repositories for FitOS

The FitOS backend, web app, and documentation have separate GitHub repositories.
Clone them as sibling directories in one local workspace. Each code repository
owns its development commands and CI checks.

The backend owns the OpenAPI contract. The web app consumes a compatible version
of that contract. The documentation repository holds shared feature specs and
provides the entry point for integrated Docker Compose development and demos.

Delta SDD Multirepo lives in an independent repository so other projects can use
the same spec-driven development workflow. FitOS can set up its environment and
track features through shared specs while Delta is being adapted. A spec identifies
the repositories involved and links their pull requests and acceptance evidence.

Migrate the product dossier from `devExpert` with its Git history. Archive the
original repository after the new clones and the integrated local startup have
been verified.
