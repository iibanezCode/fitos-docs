# Delta SDD Multirepo in FitOS

The current workspace tool is `../../tools/delta-sdd-multirepo/` from this
repository root. It is a local adaptation of Batura Quality 0.6.0. Keep the
three repository paths declared in `product.yaml` aligned with their checkouts.

From the workspace root, with Python and the pinned tooling requirements installed:

```sh
python tools/delta-sdd-multirepo/dsdd.py --root repos/fitos-docs doctor
python tools/delta-sdd-multirepo/dsdd.py --root repos/fitos-docs validate
python tools/delta-sdd-multirepo/dsdd.py --root repos/fitos-docs status
```

Status reads local Git refs. The initial catalog describes availability, and
the training delivery requires identity and persistence work before scope
freeze. The bootstrap exposes read-only process checks. Release evidence and
closing require the remaining DSDD migration work. Continue to use the local
Compose startup from [Local development](local-development.md) for smoke checks.

The availability cases are drafted from the committed baseline. JUnit names
were checked against a diagnostic run. Run the integrated smoke and CI with
the pinned application dependencies before treating the catalog as verified.
