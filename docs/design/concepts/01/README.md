# Concepts for propose 01

Accepted concept screens for member identity and routine-based strength logging. Mobile only (390×844). Built from the Mineral Wellness tokens in [`DESIGN.md`](../../../../DESIGN.md), light and dark where noted.

Canvas (private, owner access): https://claude.ai/artifact/WX3eYLajaaQ6LpHsz8WPHM

| File | Screen | Theme |
| --- | --- | --- |
| `Main.dc.html` | Sign in | light |
| `auth-registro.dc.html` | Create account, with password length indicator | light |
| `auth-correo.dc.html` | Check your email, with resend cooldown | light |
| `entreno-home.dc.html` | Entreno home: draft hero, week summary, Rutinas | light |
| `entreno-home-oscuro.dc.html` | Entreno home | dark |
| `logger.dc.html` | Session logger, active set | light |
| `logger-oscuro.dc.html` | Session logger | dark |
| `logger-conflicto.dc.html` | Logger with a stale-version conflict | light |
| `logger-resumen.dc.html` | Finish session summary | light |

`canvas.json` holds the board layout. The `.dc.html` files load `./support.js`, which the design canvas provides, so they render only inside the canvas.

## Assumptions accepted with these concepts

1. The bottom bar shows three destinations (Hoy, Entreno, Progreso). Settled: Nutrición joins with propose 10, with no placeholder (`information-architecture.md`, `DESIGN.md` v2.1).
2. The logger hides the bottom bar (focused flow) and pins "Terminar sesión" at the bottom. Settled: `entreno-tab.md` and `information-architecture.md` now say the same. The detail of a finished session at the same route keeps the bar.
3. With an active draft, "Empezar" on other routines is secondary. Settled: tapping it opens a sheet with Continuar, Descartar y empezar, and Cancelar (see `entreno-tab.md`). The sheet itself has no concept yet.
4. In the conflict state only "Cargar la última versión" is offered, and "Terminar sesión" is disabled until the latest version is loaded. Settled: loading keeps the unsaved input as a read-only list, "Tus cambios sin guardar" (see `entreno-tab.md`). The concept shows the state before loading; the state after loading has no concept yet, and its banner copy "se sustituyen" must change to say the changes are kept as a list.
5. No weight or reps steppers (settled; `entreno-tab.md` and `information-architecture.md` corrected) and no rest timer. Weight and reps use the system numeric keypad.
6. Figures in the summary (5.140 kg, 9 series, 52:14) are illustrative.

## Access concept adaptation

`identidad-acceso.html` is the accepted visual base for sign in, register and check email at 390 and 1280 px in light and dark. Its review controls show initial, loading, error and saved states. It uses semantic web token values and keeps access outside the member shell. Registration and confirmation copy does not reveal whether an account exists. Actual interactions and delivery checks remain to be verified.

## Verification and recovery concept

`identidad-recuperacion.html` is the accepted visual base for verification, forgot password and reset password at 390 and 1280 px in light and dark. Its review controls show initial, loading, error and saved states. It uses the semantic web token values. The concept shows no member shell: access remains outside the authenticated shell. Email confirmation is deliberately generic and the used/expired token state offers recovery. Product behavior and real email delivery remain subject to task and delivery verification.

## Onboarding and Ajustes concepts

`concept-02.html` (onboarding) and `concept-09.html` (Ajustes menu) live in `fitos-web` at `docs/design/concepts/01/`, at 390 and 1280 px, light and dark, with empty, loading, error and saved states. The product owner accepted both as drawn on 2026-12-07. Two differences with what T03/fitos-web builds are known and decided: onboarding is built outside the shell at `/onboarding` (the concept draws it inside), and the Ajustes menu lists only Perfil, Preferencias, Seguridad y sesiones and Datos y privacidad (the concept also draws Profesionales, Privacidad social, Auditoría and Plan, which belong to later proposes).

## Ajustes subscreens

Generated and accepted by the product owner on 2026-12-07 for T03/fitos-web. Each file is self-contained (inline tokens copied from `fitos-web` `app/design`), responsive at 390 and 1280 px, with light and dark themes, and has review controls for its states. They are listed in `DESIGN.md`.

| File | Screen | States |
| --- | --- | --- |
| `ajustes-perfil.html` | Perfil: name, timezone, kg/lb, read-only language | empty, loading, error, saved, timezone-change warning |
| `ajustes-preferencias.html` | Preferencias: light/dark theme, read-only Idioma row | empty, loading, error, saved |
| `ajustes-seguridad.html` | Seguridad y sesiones: password change and open sessions | empty, loading, wrong password, request validation error, saved |
| `ajustes-datos.html` | Datos y privacidad: entries marked as not yet available | list, loading, error (nothing is saved here, so there is no saved state) |

## Not covered yet

Desktop (1280 px) and tablet (768 px) layouts for the other listed concepts, Hoy, routine detail and editor, exercise picker, Sesiones and session detail, Progreso. Propose 01's plan stays open until these have concepts (see the design gates in [`docs/proposes.md`](../../../proposes.md)).
