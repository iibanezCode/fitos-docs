# Delivery v0.1.0 issues

## Candidates

- fitos-infra at `3dbb839c6f49f494180b4a89823bf5502ce852ba`
- fitos-backend at `738b34cf2bfc4c67a9369b27e26fc3e8fc97b86b`
- fitos-web at `6bf52e6cae75b2f638b072a290d43d00ed8f07b7`

## Blockers

- Delivery closure requires explicit confirmation of the presented results

## Attempts and exceptions

- fitos-backend/default: 3e027fd137cd4b08 (finished)
- fitos-web/default: 1903316ac1b14c4d (finished)
- fitos-web/default · tests/session-logger.test.tsx/loading empty error retry and failed autosave retain input with unload guard: failed (attempt 1903316ac1b14c4d)
  accepted: Intermittent failure on unchanged code. The test is not linked to any case verification. It passed in the previous attempt of the same candidate, a different fitos-web test also failed intermittently in another attempt, and the delivery ran on Node 22 while the package requires Node 24 or later. · Igor Ibañez

## Attempt history

- fitos-backend/default 702d68737c7d4b30: incomplete
- fitos-backend/default 0825cf53131f4120: complete
- fitos-backend/default 3e027fd137cd4b08: complete
- fitos-web/default ed35130bc66b430f: complete
- fitos-web/default ddcb6315b72a46fc: failed
- fitos-web/default 1903316ac1b14c4d: failed
