# Delivery v0.9.2 issues

## Candidates

- fitos-infra at `84d110ee8cba832751df461fbda02203daa40cd3`
- fitos-backend at `e1d355d3652922dc21d9f48a58372c6b9c192596`
- fitos-web at `7a2f06658f87a29f48eb9676723243946448b330`

## Blockers


## Attempts and exceptions

- fitos-backend/default: 1d989cf65a3b4905 (finished)
- fitos-infra/default: c70d74a19c8d4592 (finished)
- fitos-web/default: 932b915e3b964082 (finished)
- AIA-041/infra: omitted · Needs a real AI key to start the stack with and without it; no key is available here. · Igor Ibañez
- AIA-042/backend: omitted · Needs a real AI key in the environment; no key is available here. · Igor Ibañez
- HIS-022/web: failed ·  · Igor Ibañez
- HIS-022/web / 8558ca0eea484dc6: no defect reference · At 360 px and 200% zoom the title of the top bar of the cardio session detail is clipped to «Entre…»; the layout of the rows and the rest of the detail pass. It is not caused by the specs cleanup and goes to the improvements backlog. · Igor Ibañez
- NAV-010/web: failed ·  · Igor Ibañez
- NAV-010/web / da402106b16b4f3f: no defect reference · The concept 12bc/concept-01 draws the states empty, loading, degraded, off and action_card but not error and saved, and its manifest still says «debe registrar» although DESIGN.md already lists it by file. It predates the specs cleanup and needs a new concept, so it goes to the improvements backlog. · Igor Ibañez
- OFF-040/web-manual: omitted · Needs a touch device with BarcodeDetector; none is available here. · Igor Ibañez
- OFF-044/web: omitted · Needs a real phone scanning a real product; no touch device with BarcodeDetector is available here. · Igor Ibañez
- OFF-050/infra: omitted · needs a phone with the mkcert root CA and an HTTPS reverse proxy outside the Compose stack, and a backend recreate with the HTTPS origin, which cannot be done here; README text, FITOS_OFF_BASE_URL default and the compose pass-through to the backend were verified with docker compose config · Igor Ibañez

## Attempt history

- fitos-backend/default 1d989cf65a3b4905: complete
- fitos-infra/default c70d74a19c8d4592: complete
- fitos-web/default 932b915e3b964082: complete
