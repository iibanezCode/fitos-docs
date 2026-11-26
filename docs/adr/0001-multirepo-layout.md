# 0001 · Use separate repositories for FitOS

The FitOS backend, web app, and documentation have separate GitHub repositories.
Clone them as sibling directories in one local workspace. Each code repository
owns its development commands and CI checks.

The backend owns the OpenAPI contract. The web app consumes a compatible version
of that contract. The documentation repository holds shared feature specs and
provides the entry point for integrated Docker Compose development and demos.

FitOS bootstraps Delta SDD Multirepo from a local workspace tool. The documented
CLI and product manifest provide the same entry point across agent runtimes.
An independent versioned distribution is the destination after the pilot and
confirmation of the reuse terms. A spec identifies
the repositories involved and links their pull requests and acceptance evidence.

Migrate the product dossier from `devExpert` with its Git history. Archive the
original repository after the new clones and the integrated local startup have
been verified.

See [Delta SDD Multirepo in FitOS](../dsdd.md) for the shared workflow.
