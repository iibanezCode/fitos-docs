# 0001 · Use separate repositories for FitOS

FitOS uses sibling Git repositories for the backend, web app, product
documentation, and infrastructure. Each code repository owns its component
development commands and CI checks.

The backend owns the OpenAPI contract. The web app consumes a compatible version
of that contract. `fitos-docs` owns the shared specs and product decisions.
`fitos-infra` owns the integrated Compose configuration, edge routing, and
operations runbook so deployment changes have a separate repository owner.

FitOS uses the shared DSDD skills and product manifest to coordinate work
across repositories. A spec identifies the repositories involved and links
their pull requests and acceptance evidence.

Migrate the product dossier from `devExpert` with its Git history. Archive the
original repository after the new clones and the integrated local startup have
been verified.

See [Delta SDD Multirepo in FitOS](../dsdd.md) for the shared workflow.
