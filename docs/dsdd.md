# Delta SDD Multirepo in FitOS

Start a session at the FitOS workspace root and use its shared DSDD skills.
Use `dsdd-status` to see the current stage and `dsdd-setup` to incorporate
the product. The workflow helpers and reference model live in
`../../tools/dsdd/` relative to this repository.

The FitOS manifest still uses the bootstrap schema. The docs repo owns the
catalog and proposals. The sibling `fitos-infra` repo owns the Compose stack
and Caddy configuration. Agree on the decision
identity and local integration branches, and review the manifest migration
with `dsdd-setup` before using the workflow to freeze a proposal.

Use `dsdd-specs` to review the draft SYS module. Consult the identifiers
you need with `tools/dsdd/scripts/show.py` from the workspace root.
The pilot uses separate producer and consumer tests against a shared
contract. For manual points, the person reports the result from the
environment they used.
