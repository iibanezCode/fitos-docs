# Delta SDD Multirepo in FitOS

Start a session at the FitOS workspace root and use `dsdd-status` to see
the current stage. The shared skills, workflow helpers, and reference model
live in the separate DSDD checkout at `../DSDD/`, alongside the FitOS workspace.

The FitOS manifest in `product.yaml` declares the decision actor and the
local integration branch for each repository. The docs repo owns the
catalog and proposals. The sibling `fitos-infra` repo owns the Compose stack
and Caddy configuration. The backend repo declares its pytest suite and
required JUnit report in `dsdd.yaml`.

Use `dsdd-specs` to review the draft SYS module. Consult the identifiers
you need with `../DSDD/scripts/show.py` from the workspace root.
The pilot uses separate producer and consumer tests against a shared
contract. For manual points, the person reports the result from the
environment they used.
