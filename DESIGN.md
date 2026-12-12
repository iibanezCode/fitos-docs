---
name: FitOS Mineral Wellness
status: active
version: 1
supersedes: Warm precision v0
lastUpdated: "2026-11-09"
themes:
  default: light
  supported:
    - light
    - dark
description: An editorial, mineral-toned wellness system for member-owned fitness and nutrition data. Warm stone canvas, sage action color, terracotta attention color, Newsreader headlines, Geist interface text, and a muted nocturnal dark theme.
designAssets:
  sourceOfTruth:
    - input_discovery/stitch_fitos_wellness_hub/*/code.html (Tailwind token blocks)
    - input_discovery/stitch_fitos_wellness_hub/mineral_wellness/DESIGN.md
    - input_discovery/stitch_fitos_wellness_hub/mineral_nocturnal_muted/DESIGN.md
  screenReferences:
    - dashboard_general_mineral_wellness_limpio_1
    - dashboard_general_mineral_wellness_limpio_2
    - importador_datos_mineral_wellness
    - importador_datos_modo_nocturno
    - nutrici_n_asistente_ia_mineral_wellness_limpio
    - nutrici_n_asistente_ia_modo_nocturno
    - privacidad_salud_mineral_wellness_limpio
    - privacidad_salud_modo_nocturno
  superseded:
    - input_discovery/stitch_fitos_wellness_hub/nocturnal_mineral/DESIGN.md
    - dashboard_general_mineral_wellness_limpio_2 (bright mint dark palette)
  generatedConcepts:
    - docs/design/concepts/01 (propose 01: auth, Entreno home, session logger; mobile, accepted 2026-12-06)
    - fitos-web docs/design/concepts/01/concept-01.html (auth; 390 and 1280 px, light and dark; accepted 2026-12-06 with the propose 01 concepts)
    - fitos-web docs/design/concepts/01/concept-03.html (Hoy empty state; 390 and 1280 px, light and dark; accepted 2026-12-06 with the propose 01 concepts)
    - fitos-web docs/design/concepts/01/concept-04.html (Entreno home; 390 and 1280 px, light and dark; accepted 2026-12-06 with the propose 01 concepts)
    - fitos-web docs/design/concepts/01/concept-05.html (routine editor; 390 and 1280 px, light and dark; accepted 2026-12-06 with the propose 01 concepts)
    - fitos-web docs/design/concepts/01/concept-06.html (session logger with the version conflict; 390 and 1280 px, light and dark; accepted 2026-12-06 with the propose 01 concepts)
    - fitos-web docs/design/concepts/01/concept-07.html (session detail; 390 and 1280 px, light and dark; accepted 2026-12-06 with the propose 01 concepts)
    - fitos-web docs/design/concepts/01/concept-08.html (Progreso Entreno; 390 and 1280 px, light and dark; accepted 2026-12-06 with the propose 01 concepts)
    - docs/design/concepts/01/identidad-acceso.html (sign in, register and check email; 390 and 1280 px, light and dark; visual base accepted 2026-12-07)
    - docs/design/concepts/01/identidad-recuperacion.html (verification and password recovery; 390 and 1280 px, light and dark; visual base accepted 2026-12-07)
    - fitos-web docs/design/concepts/01/concept-02.html (onboarding; 390 and 1280 px, light and dark; accepted as drawn 2026-12-07; T03 builds it outside the shell at /onboarding)
    - fitos-web docs/design/concepts/01/concept-09.html (Ajustes menu; 390 and 1280 px, light and dark; accepted as drawn 2026-12-07; T03 lists only the sections it builds)
    - docs/design/concepts/01/ajustes-perfil.html (Ajustes > Perfil with timezone-change warning; 390 and 1280 px, light and dark; accepted 2026-12-07)
    - docs/design/concepts/01/ajustes-preferencias.html (Ajustes > Preferencias; 390 and 1280 px, light and dark; accepted 2026-12-07)
    - docs/design/concepts/01/ajustes-seguridad.html (Ajustes > Seguridad y sesiones; 390 and 1280 px, light and dark; accepted 2026-12-07)
    - docs/design/concepts/01/ajustes-datos.html (Ajustes > Datos y privacidad; 390 and 1280 px, light and dark; accepted 2026-12-07)
    - fitos-web docs/design/concepts/10a/concept-01.html (propose 10a: Nutrición > Día with date strip, pinned summary, meals, empty and future states; 390 and 1280 px, light and dark; accepted 2026-12-09)
    - fitos-web docs/design/concepts/10a/concept-02.html (propose 10a: Añadir alimento with search, quantity sheet, manual food and quick entry; 390 and 1280 px, light and dark; accepted 2026-12-09)
    - fitos-web docs/design/concepts/12bc/concept-01.html (propose 12bc: Asistente chat with empty, loading, degraded, off and action card states, conversation list and delete confirmation; 390 and 1280 px, light and dark; accepted 2026-12-09)
    - fitos-web docs/design/concepts/10bc/concept-01.html (propose 10bc: Nutrición > Objetivo with active target, editor, history and Día summary with remaining, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; passes the design gates, reviewed 2026-12-10 for v0.4.1)
    - fitos-web docs/design/concepts/10bc/concept-02.html (propose 10bc: Nutrición > Recetas with list, detail, log sheet and step editor, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; passes the design gates, reviewed 2026-12-10 for v0.4.1)
    - fitos-web docs/design/concepts/05/concept-01.html (propose 05: Entreno > detalle de rutina con Editar, Empezar, Duplicar, Archivar y Eliminar, vista Rutinas archivadas en solo lectura y diálogo de confirmación de Eliminar, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-10; passes the design gates)
    - fitos-web docs/design/concepts/08ab/concept-01.html (propose 08ab: Progreso > Cuerpo with latest weight, weight chart with trend, waist chart, history, add and edit sheet and delete confirmation, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-10; passes the design gates)
    - fitos-web docs/design/concepts/08ab/concept-02.html (propose 08ab: Progreso > Entreno with week summary and target, records, exercise progression and weekly volume, Editar objetivo sheet, Hoy tiles with streak and weight and the finish summary with beaten records, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-10; passes the design gates)
    - fitos-web docs/design/concepts/14/concept-01.html (propose 14: Comunidad > Perfil with username, per-field visibility, private state and the friend and visitor previews, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-11; passes the design gates)
    - fitos-web docs/design/concepts/14/concept-02.html (propose 14: Comunidad > Amigos with requests, friends, Más actions and the block and report sheets, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-11; passes the design gates)
    - fitos-web docs/design/concepts/14/concept-03.html (propose 14: Comunidad > Notificaciones with the bell dot and the single unread count, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-11; passes the design gates)
    - fitos-web docs/design/concepts/14/concept-04.html (propose 14: public profile /u/[handle] outside the shell with the safe not-found state, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-11; passes the design gates)
    - fitos-web docs/design/concepts/04-03/concept-01.html (propose 04-03: Entreno > Crear ejercicio sheet over the exercise picker with the duplicate and reserved-name states, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-11; passes the design gates)
    - fitos-web docs/design/concepts/04-03/concept-02.html (propose 04-03: Entreno > Biblioteca de ejercicios with search, Todos, Mis ejercicios and Archivados filters, Propio and Catálogo tags and Restaurar, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-11; passes the design gates)
    - fitos-web docs/design/concepts/04-03/concept-03.html (propose 04-03: Entreno > Ficha del ejercicio with summary, edit with the rename notice, archive or delete confirmation and Restaurar, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-11; passes the design gates)
    - fitos-web docs/design/concepts/04-03/concept-04.html (propose 04-03: Entreno hero with Entreno libre and the Continuar sesión draft state, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-11; passes the design gates)
    - fitos-web docs/design/concepts/04-03/concept-05.html (propose 04-03: Entreno libre logger empty state with Añadir tu primer ejercicio, the editable name and the discard confirmation, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-11; passes the design gates)
    - fitos-web docs/design/concepts/04-03/concept-06.html (propose 04-03: Entreno libre finish summary with Guardar como rutina, Ver rutina and Reintentar, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-11; passes the design gates)
    - fitos-web docs/design/concepts/10de/concept-01.html (propose 10de: Nutrición > Añadir alimento > Open Food Facts search with code typed, product detail, copy form and the Ajustes attribution, plus empty, loading, error, unavailable and saved states; 390 and 1280 px, light and dark; accepted 2026-12-11; passes the design gates)
    - fitos-web docs/design/concepts/10de/concept-02.html (propose 10de: Nutrición > Añadir alimento > Escanear código with the permission notice, scanning, unreadable, unsupported and denied states and the typed code field, plus loading, error, unavailable and saved states; 390 and 1280 px, light and dark; accepted 2026-12-11; passes the design gates)
    - fitos-web docs/design/concepts/07/concept-01.html (propose 07: Entreno > Registrar cardio logger with the stopwatch (empty, running, paused, saved, error and draft version conflict states) and the review at finish, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-11; passes the design gates)
    - fitos-web docs/design/concepts/07/concept-02.html (propose 07: Entreno > Registrar cardio manual form with duration, distance, average heart rate and notes, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-11; passes the design gates)
    - fitos-web docs/design/concepts/07/concept-03.html (propose 07: Historial > cardio session row and detail with total duration, distance and average pace, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-11; passes the design gates)
    - fitos-web docs/design/concepts/07/concept-04.html (propose 07: Progreso > Entreno cardio block with weekly sessions, duration and distance, each chart with a text summary and a table, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-11; passes the design gates)
    - fitos-web docs/design/concepts/07/concept-05.html (propose 07: Entreno > routine editor for a cardio routine with duration and distance targets, and the exercise picker with cardio exercises, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-11; passes the design gates)
    - fitos-web docs/design/concepts/07/concept-06.html (propose 07: Entreno > Registrar cardio entry in the hero, the empty state and the draft in progress, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-11; passes the design gates)
colors:
  light:
    canvas: "#FAF6F0"
    canvas-muted: "#F2ECE1"
    surface: "#FFFFFF"
    surface-muted: "#F7F2E9"
    surface-sunken: "#EAE2D5"
    text-primary: "#1E2124"
    text-secondary: "#635C53"
    text-tertiary: "#6E665C"
    border-subtle: "#E5DCCE"
    border-strong: "#D6CBB8"
    action: "#4D6E4A"
    action-hover: "#3B5838"
    action-text: "#3B5838"
    on-action: "#FFFFFF"
    action-soft: "#E5EFE3"
    action-pill: "#EDF5EB"
    attention: "#D98A6C"
    attention-text: "#9E5538"
    attention-soft: "#FDF1EB"
    caution: "#B45309"
    caution-soft: "#FEF5E7"
    danger: "#BA1A1A"
    focus: "#3B5838"
  dark:
    canvas: "#1F232A"
    canvas-muted: "#181B21"
    surface: "#21262E"
    surface-raised: "#272C35"
    surface-sunken: "#14171D"
    text-primary: "#F3F1EC"
    text-secondary: "#A7ADB8"
    text-tertiary: "#8B929E"
    border-subtle: "#2D333D"
    border-strong: "#38404D"
    action: "#6F966B"
    action-hover: "#7AA077"
    action-text: "#AAD1A5"
    on-action: "#132312"
    action-soft: "#2C352F"
    action-pill: "#26332A"
    attention: "#B5967F"
    attention-text: "#D3B49A"
    attention-soft: "#3A2E25"
    caution: "#C5B59B"
    caution-soft: "#3A3327"
    danger: "#FFB4AB"
    focus: "#AAD1A5"
typography:
  display:
    fontFamily: Newsreader
    fontWeight: "400"
  heading:
    fontFamily: Newsreader
    fontWeight: "500"
  body:
    fontFamily: Geist
    fontWeight: "400"
  label:
    fontFamily: Geist
    fontWeight: "600"
  numeric:
    fontFamily: Newsreader
    fontWeight: "400"
  tabular:
    fontFamily: Geist
    fontWeight: "500"
    fontFeature: "tabular-nums"
rounded:
  xs: 0.25rem
  sm: 0.375rem
  md: 0.625rem
  lg: 0.875rem
  xl: 1.25rem
  full: 9999px
spacing:
  xs: 0.25rem
  sm: 0.5rem
  md: 1rem
  lg: 1.5rem
  xl: 2.5rem
  xxl: 4rem
breakpoints:
  mobile: 390px
  tablet: 768px
  desktop: 1024px
  wide: 1440px
---

# FitOS Design System — Mineral Wellness

## Overview

**Mineral Wellness** is the visual direction for FitOS. It replaces the provisional "Warm precision" v0 and the earlier "Bio-Precision Engine" reference set.

The system reads like a well-made wellness journal rather than a clinical telemetry console or a gym app: warm stone and paper surfaces, sage for action and positive state, terracotta for attention and estimates, an editorial serif for hierarchy, and a precise geometric sans for everything operational.

Core principles:

1. **Grounded, not clinical.** Warm mineral surfaces, soft warm borders, natural accents.
2. **Editorial hierarchy.** Newsreader carries titles and hero metrics; Geist carries controls and dense data.
3. **Quiet precision.** Numbers are exact and aligned; detail is progressively disclosed.
4. **Member-owned.** Privacy, export, and revocation are first-class screens, not buried settings.
5. **Uncertainty is visible.** Estimates, low confidence, and imported data are labelled.
6. **Responsive by default.** One system for phone, tablet, and desktop.
7. **Two themes, one system.** Light is the default; dark is a first-class alternative, not an inverted afterthought.

## Source of Truth and Precedence

The updated `input_discovery/stitch_fitos_wellness_hub/` set is now the visual source. It is authoritative for color, typography, shell layout, and component look. It is **not** authoritative for product scope, content, or security claims.

When sources disagree, use this precedence:

1. **Tailwind token blocks inside `code.html`** — the values actually rendered.
2. **`mineral_wellness/DESIGN.md` and `mineral_nocturnal_muted/DESIGN.md`** — intent and rationale.
3. **Screenshots (`screen.png`)** — composition and visual weight.
4. Everything else — historical input.

The generated `DESIGN.md` files contain drift and must be read with care:

| Drift | Resolution |
| --- | --- |
| `mineral_wellness/DESIGN.md` specifies Manrope for body text and a `#E2DBD0` canvas. | The HTML uses **Geist** and **`#FAF6F0`**. Geist and the HTML values win. |
| `mineral_wellness/DESIGN.md` specifies `#5F825C` primary. | The screens use **`#4D6E4A`** (hover `#3B5838`). HTML wins. |
| Light screens use three different shell colors (`#EFE9DF`/`#E4DCCB`, `#F2ECE1`, `#FAF6F0`). | Normalize to the shared token config: canvas `#FAF6F0`, app rail `#F2ECE1`, cards `#FFFFFF`. |
| Dark screens split into two systems: muted sage (`#7AA077`) and bright mint (`#75DAA8`). | **Muted wins.** `nocturnal_mineral/DESIGN.md` and `dashboard_general_mineral_wellness_limpio_2` are superseded. |
| Dark cards use smaller corner radii than light cards. | One radius scale for both themes. Theme changes color, not geometry. |

Other `code.html` files in that folder are reference implementations, not templates to copy literally. Rebuild with project components and semantic tokens.

## Reference Content Is Not Product Scope

The screens depict a clinical performance director ("Dr. Alex Vance", HRV, TSS, CGM, glucose, micronutrients, multiple live sources, "FitOS Engine v2.4"). That persona is **mock content**. The MVP member remains an autonomous general-public user.

Never implement, because a reference screen shows it:

- Wearable/CGM sync, HRV, strain/TSS, glucose, or micronutrient telemetry.
- Clinical titles, diagnoses, "prescription" language, or medical-grade claims.
- Multiple "live sources" or a background sync engine that does not exist.
- Zero-knowledge, end-to-end encryption, "E2EE v4.1", or "medical grade" claims unless the implementation and a review actually support them.

Privacy screens must describe the **real** security model: Argon2id password hashing, `HttpOnly` session cookies, private object storage with time-limited access, backend authorization checks, audit events, and scoped professional grants. No marketing claim may exceed the implementation.

## Design Stability Contract

The direction is now confirmed. Execution details may still be refined, but changes must not be ad hoc.

### Stable

- Semantic token roles and their meaning.
- Light and dark themes with the same component geometry.
- Accessibility rules: contrast, focus visibility, keyboard access, touch targets, non-color status.
- Responsive breakpoints and mobile behavior.
- Information hierarchy, provenance, and uncertainty rules.
- Editorial serif for titles and hero metrics; Geist for controls and body.

### Refinable without a new direction

- Exact hex values within the same mineral/sage/terracotta family.
- Spacing rhythm, shadow depth, and component micro-layout.
- Chart styling and component micro-layout within the chosen libraries.
- Screen composition, as long as hierarchy and provenance rules survive.

### Requires a versioned decision

- Replacing the serif/sans pairing.
- Moving to a high-contrast, neon, or clinical visual language.
- Dropping dark mode.
- Introducing a second design system for the professional surface.

### Implementation rule

- Feature code consumes **semantic tokens or CSS variables**, never raw hex values.
- A palette change is a theme-layer change plus a contrast and visual pass, not a feature rewrite.
- Feature specs reference roles (`action.primary`, `attention.estimate`), not colors.
- Update this document and its changelog when the system changes.

## Token Architecture

| Layer | Examples | Stability |
| --- | --- | --- |
| Brand primitives | `stone-50`, `sage-600`, `terracotta-400` | Refinable |
| Semantic roles | `bg.canvas`, `surface.card`, `text.primary`, `action.primary`, `attention.estimate` | Stable contract |
| Component tokens | `button.primary.bg`, `card.border`, `input.focus.ring` | Mostly stable |
| Feature code | `bg-canvas`, `text-primary`, `bg-action` | Stable API |

CSS variables are defined once per theme and mapped into Tailwind. Components never branch on theme manually.

```css
:root {
  --bg-canvas: #FAF6F0;
  --surface-card: #FFFFFF;
  --text-primary: #1E2124;
  --action-primary: #4D6E4A;
  --attention-estimate: #9E5538;
  --focus-ring: #3B5838;
}

.dark {
  --bg-canvas: #1F232A;
  --surface-card: #21262E;
  --text-primary: #F3F1EC;
  --action-primary: #6F966B;
  --attention-estimate: #D3B49A;
  --focus-ring: #AAD1A5;
}
```

## Color

### Light theme (default)

| Role | Value | Use |
| --- | --- | --- |
| `bg.canvas` | `#FAF6F0` | App background and content canvas. |
| `bg.canvas-muted` | `#F2ECE1` | Sidebar/rail, secondary panels. |
| `surface.card` | `#FFFFFF` | Cards, sheets, inputs. |
| `surface.muted` | `#F7F2E9` | Recessed rows, table headers, hover fills. |
| `surface.sunken` | `#EAE2D5` | Tracks, inactive segments, wells. |
| `text.primary` | `#1E2124` | Headings and primary text. |
| `text.secondary` | `#635C53` | Metadata, descriptions. |
| `text.tertiary` | `#6E665C` | Small auxiliary text. Do not use the raw `#877E73` from the screens for small text; it fails AA. |
| `border.subtle` | `#E5DCCE` | Dividers, input borders. |
| `border.strong` | `#D6CBB8` | Card outlines and structural boundaries. |
| `action.primary` | `#4D6E4A` | Primary buttons, active navigation, chart series 1. |
| `action.hover` | `#3B5838` | Hover and pressed state. |
| `action.text` | `#3B5838` | Sage text, links, and emphasis. |
| `on-action` | `#FFFFFF` | Text and icons on a filled sage surface. |
| `action.soft` | `#E5EFE3` | Selected rows, subtle positive tint. |
| `action.pill` | `#EDF5EB` | Success/active chips. |
| `attention` | `#D98A6C` | Attention fills, icons, decorative accents. **Never small text.** |
| `attention.text` | `#9E5538` | Terracotta text: estimates, review labels, links. |
| `attention.soft` | `#FDF1EB` | Estimate/review backgrounds. |
| `caution` | `#B45309` | Caution text, icons, and chart lines. |
| `caution.soft` | `#FEF5E7` | Caution background. |
| `danger` | `#BA1A1A` | Errors and destructive actions. |
| `focus` | `#3B5838` | Focus ring. |

### Dark theme

| Role | Value | Use |
| --- | --- | --- |
| `bg.canvas` | `#1F232A` | App background and content canvas. |
| `bg.canvas-muted` | `#181B21` | Sidebar/rail, header. |
| `surface.card` | `#21262E` | Cards and inputs. |
| `surface.raised` | `#272C35` | Nested panels, hovered rows. |
| `surface.sunken` | `#14171D` | Tracks and wells. |
| `text.primary` | `#F3F1EC` | Headings and primary text. |
| `text.secondary` | `#A7ADB8` | Metadata, descriptions. |
| `text.tertiary` | `#8B929E` | Auxiliary text. |
| `border.subtle` | `#2D333D` | Dividers and input borders. |
| `border.strong` | `#38404D` | Card outlines. |
| `action.primary` | `#6F966B` | Primary buttons and active navigation. |
| `action.hover` | `#7AA077` | Hover and pressed state. |
| `action.text` | `#AAD1A5` | Links, emphasis text, chart series 1. |
| `on-action` | `#132312` | Text and icons on a filled sage surface. |
| `action.soft` | `#2C352F` | Selected rows and subtle tint. |
| `action.pill` | `#26332A` | Success/active chips. |
| `attention` | `#B5967F` | Attention fills and icons. |
| `attention.text` | `#D3B49A` | Terracotta text and estimates. |
| `attention.soft` | `#3A2E25` | Estimate/review background. |
| `caution` | `#C5B59B` | Caution text, icons, and fill. |
| `caution.soft` | `#3A3327` | Caution background. |
| `danger` | `#FFB4AB` | Errors and destructive actions. |
| `focus` | `#AAD1A5` | Focus ring. |

Rules:

- Primary buttons are solid sage with white text in light (`#4D6E4A` / `#FFFFFF`, 5.8:1) and dark text in dark (`#6F966B` / `#132312`, 4.9:1). Never use white on the dark sage.
- Terracotta is an attention signal, not an error color. Errors use `danger`.
- Never communicate status with color alone; pair with text or an icon.
- Do not gradient base surfaces. Keep a subtle sage wash, under 8% opacity and never behind
  body text, only on the Hoy header and the empty-state hero. All other cards are flat.

### Data visualization

| Series | Light | Dark | Meaning |
| --- | --- | --- | --- |
| 1 | `#4D6E4A` | `#AAD1A5` | Primary trend: volume, calories, main metric. |
| 2 | `#9E5538` | `#B5967F` | Comparison or secondary metric. |
| 3 | `#B45309` | `#C5B59B` | Estimates, caution, target line. |
| 4 | `#6A8E8A` | `#7E9E9A` | Optional fourth series (eucalyptus, from the design-system file, not present in screens). |
| Grid | `#EAE2D5` | `#2D333D` | Grid lines and axes. |
| Track | `#EAE2D5` | `#14171D` | Bar/ring background. |

Charts cap at four series. Use semantic token colors and direct labels; do not add pattern
fills in the MVP. Range charts use dash variation only for a target line, never for a
series. Any chart too dense for four series falls back to the accessible table.

### Measured contrast

| Pair | Ratio | Verdict |
| --- | --- | --- |
| `#1E2124` on `#FAF6F0` | 15.0:1 | Pass |
| `#635C53` on `#FAF6F0` | 6.1:1 | Pass |
| `#6E665C` on `#FAF6F0` | 5.3:1 | Pass (use instead of `#877E73`) |
| `#FFFFFF` on `#4D6E4A` | 5.8:1 | Pass |
| `#4D6E4A` on `#FFFFFF` | 5.8:1 | Pass |
| `#9E5538` on `#FAF6F0` | 5.1:1 | Pass for text |
| `#9E5538` on `#FDF1EB` | 5.0:1 | Pass |
| `#B45309` on `#FEF5E7` | 4.7:1 | Pass |
| `#D97706` on `#FEF5E7` | 3.0:1 | **Fail for text** — decorative fill only |
| `#D98A6C` on `#FFFFFF` | 2.7:1 | **Fail** — fill/icon only |
| `#877E73` on `#FAF6F0` | 3.7:1 | **Fail for small text** |
| `#F3F1EC` on `#1F232A` | 14.0:1 | Pass |
| `#A7ADB8` on `#1F232A` | 7.0:1 | Pass |
| `#7AA077` on `#1F232A` | 5.4:1 | Pass |
| `#6F966B` on `#1F232A` | 4.7:1 | Pass |
| `#132312` on `#6F966B` | 4.9:1 | Pass |
| `#AAD1A5` on `#1F232A` | 9.3:1 | Pass |
| `#B5967F` on `#1F232A` | 5.7:1 | Pass |
| `#8B929E` on `#1F232A` | 5.0:1 | Pass |

Re-check contrast whenever a token changes. Target WCAG 2.1 AA: 4.5:1 for normal text, 3:1 for large text and UI boundaries.

## Typography

**Newsreader** (Google Fonts, optical size axis) for display and editorial hierarchy. **Geist** for interface text, controls, and dense data.

| Style | Family | Size / line height | Weight | Use |
| --- | --- | --- | --- | --- |
| Display | Newsreader | 56 / 60 | 400 | Marketing and large hero only. |
| Page title (H1) | Newsreader | 36 / 42 desktop, 30 / 36 mobile | 400–500 | Page title, one per screen. |
| Section title (H2) | Newsreader | 24 / 32 | 500 | Major sections. |
| Card title (serif) | Newsreader | 20 / 28 | 500 | Dashboard and feature cards. |
| Card title (sans) | Geist | 15 / 22 | 600 | Dense list and panel titles. |
| Body | Geist | 14 / 22 | 400 | Default interface text. |
| Body small | Geist | 13 / 20 | 400 | Metadata, helper text. |
| Body micro | Geist | 12 / 18 | 400 | Captions and units. |
| Label | Geist | 12 / 16 | 500–600 | Field labels, chips, table headers. |
| Eyebrow | Geist | 11 / 14, `0.08em` tracking, uppercase | 600 | Section eyebrows only. |
| Hero metric | Newsreader | 40–48 / 1.05, `tracking-tight` | 400 | KPI values, calorie totals. |
| Tabular number | Geist | 13–14 / 20, `tabular-nums` | 500 | Tables, set lists, aligned figures. |

Rules:

- Use `font-variant-numeric: tabular-nums` for any number that must align in a column or update in place.
- Hero metrics may use Newsreader; tabular data uses Geist.
- Mobile reduces the page title and hero metric by one step; body copy stays at 14 px minimum, with 12–13 px reserved for metadata and units.
- Spanish copy uses sentence case. Reserve uppercase for short eyebrows and labels.
- Do not use italic except for a deliberate editorial emphasis, never for form labels or data.
- Maximum reading width ~68 characters.

## Layout

### Desktop shell (≥ 1024 px)

- Fixed sidebar: **256 px** (`w-64`), full height, muted canvas background.
- Sidebar order: wordmark, the four primary destinations, a **Herramientas** group
  (Importar, Asistente, Comunidad), then the account row at the bottom. Do not hide the
  global tools behind Hoy or the avatar on desktop; the sidebar is their canonical home.
- Fixed top bar: **64 px** (`h-16`), offset by the sidebar, translucent canvas with blur and a 1 px bottom border.
- Top bar content: notification bell only. No global search. The account entry is the
  sidebar account row, not a second avatar in the top bar.
- Content: padding 32 px, inner max-width **1240 px**, 12-column grid with 24 px gutters.
- Common composition: 4 KPI cards on one row; then a 7/5 or 8/4 column split for primary and secondary panels.
- Card padding 20–24 px; section gap 20–32 px.

### Tablet (768–1023 px, at least 600 px tall)

- Sidebar collapses to an **icon rail** (72–80 px) with the four primary destinations
  and the account row at the bottom. Labels appear on hover and focus; every icon has an
  accessible name. This is a decision, not an option: no drawer in the MVP.
- Global tools move to a **Herramientas** overflow in the top bar. The top bar also holds
  the bell, so the top bar has two trailing controls, not three. The avatar is not
  duplicated in the bar.
- Top bar remains 64 px; no global search.
- Content uses an 8-column grid, 24 px margins, 20 px gutters.
- KPI cards go 2×2; two-column panels become stacked or 1:1.
- Viewports shorter than 600 px use the mobile shell even at tablet width, so landscape
  phones keep the bottom bar.

### Mobile (< 768 px)

- No sidebar. Top bar 56–64 px with back or page title, at most three trailing 44 px
  controls (assistant for pro members, bell, avatar), and no text badge. The title
  truncates before a control is dropped.
- Bottom navigation with four destinations: **Hoy, Entreno, Nutrición, Progreso**.
  Importar, Asistente, Comunidad, and Ajustes live in the avatar menu; notifications use
  the bell. The assistant icon in the top bar is a pro shortcut, not the only entry.
- Active bottom item uses `action.primary` for icon and label; inactive uses
  `text.secondary`. No solid fill and no per-item pill.
- Single column, 16 px margins, 16 px gutters.
- Cards full width, 16–20 px padding.
- Tables become stacked definition rows with visible labels.
- Sticky primary action on long forms, with safe-area padding.
- Charts simplify: fewer ticks, one series highlighted, text summary always visible.

### Shell invariants

These are non-negotiable; `docs/information-architecture.md` owns the full rule set.

- Four primary destinations maximum for members; four for trainers, three for
  nutritionists.
- Global tools never take a tab and always have one canonical entry per viewport.
- One segmented control per screen; range and filter controls are buttons or sheets.
- Mobile top bar: three trailing controls maximum, no text badges.
- Each tab preserves its stack and scroll; in-tab state is URL-addressable.
- Focused flows hide the bottom bar; list/detail keeps it; back restores the exact
  state.

### Spacing

4 px base scale: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64.

- Card padding: 16 px mobile, 20–24 px desktop.
- Section gap: 24 px mobile, 32 px desktop.
- Form field gap: 16 px; group gap: 24 px.
- Dense list rows: 44–52 px.

## Shape and Elevation

| Token | Value | Use |
| --- | --- | --- |
| `xs` | 4 px | Checkboxes, tiny tags. |
| `sm` | 6 px | Compact controls, avatar fallback. |
| `md` | 10 px | Compact controls and small buttons. |
| `lg` | 14 px | Buttons, navigation items, segmented controls. |
| `xl` | 20 px | Cards, panels, modals. |
| `full` | 9999 px | Status chips, avatars, toggles. |

- Cards use `xl` (20 px); navigation items and buttons use `lg` (14 px).
- Do not mix radii inside one component group.
- Shadows are warm-tinted and restrained:
  - Light: `0 1px 2px rgba(40,30,20,0.04)`, `0 8px 24px -4px rgba(50,47,44,0.06)`.
  - Dark: `0 1px 2px rgba(0,0,0,0.25)`, `0 8px 24px -4px rgba(0,0,0,0.30)`.
- Depth comes from tonal layers and 1 px borders first; shadow only for floating or interactive cards.

## Components

### Application shell

- **Sidebar:** wordmark at top (serif, 20 px), the four primary destinations, then a
  **Herramientas** group (Importar, Asistente, Comunidad) at 14 px with 20 px icons,
  then the account row at the bottom. No undefined status card.
- **Active navigation:** solid `action.primary` fill with contrasting text, `lg` radius. Inactive: `text.secondary`, hover `surface.muted`.
- **Top bar:** notification bell only; the account entry is the sidebar account row. The
  bell carries a single unread count; an import needing review is a dot on the bell,
  never a separate text badge.
- **No global search field and no sync/status pill.**
- **Mobile bottom bar:** icon plus label, active in `action.primary` without a fill; the
  active item exposes `aria-current="page"`.

### Buttons

- **Primary:** `action.primary` fill, contrasting text, 14 px radius, 36–40 px height on desktop and 44 px minimum on mobile, 12–14 px semibold text.
- **Secondary:** `surface.card` fill, 1 px `border.subtle`, `text.primary`; hover `surface.muted`.
- **Ghost:** transparent, `text.secondary`; hover `surface.muted`.
- **Destructive:** `danger` text or fill with a confirmation step. Never a bare icon-only destructive action.
- **Icon button:** 36–40 px square, `md`/`lg` radius, 1 px border, centered 20 px icon.
- Every interactive element has a visible focus ring: 2 px `focus` at 2 px offset, or an equivalent verified ring.

### Cards and KPI tiles

- `surface.card`, 1 px `border.strong`, 20 px radius, restrained shadow.
- KPI tile: 12 px label, hero metric in Newsreader with a small sans unit, optional delta with arrow and sign, optional progress track, optional provenance caption.
- Do not place more than one primary action in a card.
- Avoid nesting cards more than two levels; use `surface.muted` rows inside a card instead.

### Inputs and forms

- 44 px minimum height on touch; 1 px `border.subtle`; `surface.card`; 14 px radius.
- Label above the field; helper text below; error text in `danger` with an icon.
- Focus: `action.primary` border plus a 2–3 px soft sage ring.
- Placeholders never replace labels.
- Numeric fields use the right `inputmode` and tabular numerals.
- Validation appears inline and on submit; never move focus without announcing the error.

### Chips, badges, and status

- Full-radius pills, 12 px label, optional 8 px dot.
- Positive/active: `action.pill` background with `action.hover` text.
- Estimate/review: `attention.soft` with `attention.text`.
- Caution: `caution.soft` with `caution` text.
- Neutral: `surface.muted` with `text.secondary`.
- Blocked/error: danger tint with `danger` text.
- Always include text; a dot alone is not a status.

### Tables and lists

- Header row in `surface.muted`, 12 px semibold labels, left aligned.
- Rows 44–52 px, 1 px `border.subtle` dividers, tabular numerals.
- Source/provenance column or caption for imported data.
- On mobile, convert rows to stacked label/value blocks; never horizontal-scroll primary data.
- Sort and filter controls are visible text controls, not hidden behind an unlabeled icon.

### Navigation and segmented controls

- Segmented control sits in a `surface.muted` tray with `lg` radius; the active segment is `surface.card` with a 1 px border and a subtle shadow.
- Tabs use the same geometry as segmented controls; do not mix underline tabs and pill tabs in one screen.
- **One segmented control per screen.** It switches views inside a tab. A date, range,
  or filter is a compact button or a sheet, never a second row of pills.
- Primary destinations live in the shell only. Never duplicate them as a segment.
- Breadcrumbs only on deep detail pages.
- Icon-only controls need an accessible name; the mobile top bar never exceeds three
  trailing controls.

### Charts

- Sage primary line/area, terracotta comparison, caution for estimates or target lines.
- Muted grid, no 3D, no heavy gradients, no animated flourishes.
- Always provide a text summary and an accessible data table alternative.
- Label axes with units and show the date range.
- Distinguish exact and estimated series with both color and line style.
- Dark charts use the dark series tokens; never reuse light grid colors.

### Import review

- Two-column desktop layout: source/preview on the left, extracted or mapped fields on the right.
- Mobile: stacked with a sticky confirm bar.
- Each field shows value, unit, and confidence (`Alta`, `Media`, `Baja`, `Revisar`).
- Estimates use `attention.soft` plus explanatory text, never color alone.
- Duplicates and unmapped items are grouped, not hidden in a long list.
- Primary: `Confirmar y guardar`; secondary: `Descartar`. Destructive batch actions require a typed or explicit confirmation.

### Assistant

- Clear scope statement: answers use the member's data only.
- Suggested prompts as chips.
- Answers cite the data range used and link to the underlying record.
- Proposed writes appear as a supervised action card with **Revisar** and **Descartar**;
  Revisar opens the owning screen prefilled, and the save there is the acceptance. No
  silent writes.
- Denied or out-of-scope requests explain the limit without leaking data.
- Keep chat bubbles low-contrast and readable; the member's messages use `action.primary` with contrasting text, the assistant uses `surface.muted`.

### Privacy and professional access

- Encryption/status cards may use the sage tint, but only for verified states.
- Access list rows show professional name, specialty, scopes, granted date, and a revoke action.
- Revocation is a visible primary-risk action with a confirmation dialog that explains the immediate effect.
- Do not use fear-based copy. Explain what is shared, what is not, and how to stop it.
- Security claims must be literal and verifiable; see "Reference Content Is Not Product Scope".

### Social surfaces

- **Streak badge:** compact pill in the Hoy header, for example "4 semanas". Numeric,
  no flame icon, no countdown, no loss-pressure copy.
- **Visibility chip:** text chip using the status palette: "Privado" (neutral),
  "Amigos" (sage tint), "Público" (terracotta tint). Text always accompanies color.
- **Avatar:** 32–40 px circle of generated initials in Geist medium on a deterministic
  token color. There is no photo upload in the MVP, and the avatar never carries status.
- **Friend row:** avatar, display name or handle, streak, weekly consistency, and an
  overflow action for remove, block, or report. No ranking position and no
  "ahead/behind" framing.
- **Public profile:** editorial header with avatar, name, handle, optional bio, and
  only the allowlisted metrics. A private profile shows a minimal neutral page.
- **Privacy controls:** one decision per row with plain-language explanation; the
  member can preview the public view before enabling it.
- Social screens use the same canvas, cards, and type scale as the rest of the app.
  Do not introduce a separate playful or gamified visual language.

### Empty, loading, and error states

- Empty states explain what will appear and offer one primary action.
- Skeletons match the final layout; avoid spinners for page-level content.
- Errors state what happened, what to do, and whether data was saved.
- Destructive failures keep the user's input and offer a retry.

## Screen Patterns

These are structural, not wireframes. Layout may evolve; hierarchy, tokens, and provenance rules may not.

### 1. Today dashboard

- Read-only daily briefing: no logging, starting, editing, or uploading. The only
  interactions are navigation shortcuts and a quiet layout customization control.
- Page title, date, greeting, summary line, and a streak badge.
- Three domain tiles: training, nutrition, progress. Each navigates; none is an action.
- Supporting modules: week strip, today timeline, weekly pulse, highlights,
  professional, data status, and social, in that default order.
- Social and professional cards appear only when sharing or a relationship is active.
- On mobile the three domain tiles collapse into one compact 3-up strip (number, label,
  delta), not three full navigation rows; the sparkline is dropped because the week
  strip carries the shape. Desktop keeps the richer tiles.
- Maximum 3–4 primary cards above the fold on mobile; the compact domain strip always
  remains visible. The first screen must include at least one item the member does not
  already know, such as a highlight, a pending proposal, or the next session. The layout
  is customizable, but the header and the domain strip stay fixed.

### 2. Training

- Structure: start/continue hero, weekly summary, then Rutinas and Sesiones segments.
- Routine cards with exercise count, last performed, and start action. Duration appears
  only on routine detail when targets exist.
- Session logging with large touch targets, set rows, and a sticky finish action. No
  rest timer in the MVP.
- Imported sessions are editable and keep a visible source badge and provenance link.
- History list with date, type, duration, volume or distance, and provenance.
- Exercise progress and weekly analytics live in Progreso, not in this tab.

### 3. Nutrition

- Segments **Día / Recetas / Objetivo** sit directly under the page title. The selected
  day's date strip and macro summary follow inside Día. Segments never sit at the bottom
  or beside the tab bar.
- Daily energy and macro summary at the top; meals follow the member's labels.
- Food search with barcode scanning on mobile and source labels (Open Food Facts,
  manual, imported).
- Recipe detail with ingredients, servings, and per-serving macros.
- Quick entries are visibly badged and never look like a food.
- Targets show whether they are self-set or professional-proposed.
- Estimates and low-confidence values are visibly marked.

### 4. Progress

- Three segments: Cuerpo, Entreno, Nutrición. This is the screen's only segmented
  control.
- Range control starts at 7 days; 30 and 90 days appear as history accumulates. It is a
  compact "7 días ▾" button that opens a sheet, not a second segmented row.
- Weight: latest value, change over the range, raw points plus smoothed trend. Waist
  is a separate chart in cm, never a dual axis with kg.
- Training: weekly volume first, session frequency and exercise progression next;
  duration or distance for a mostly cardio range.
- Nutrition: average intake over logged days, adherence against the target active each
  day, and logging consistency shown separately.
- Every chart has a text summary and a table alternative. Missing data is "sin
  registro", never zero.
- The only write is add/edit/delete body measurement.

### 5. Import center

- Sources/status area at the top, then upload and recent batches.
- Batch list: source, status, counts, date.
- Review screen: mapping, duplicates, low-confidence records, validation errors.
- Confirmation summary and revert action with consequences explained.
- Provenance detail per imported record.
- Allowance indicator: current plan and remaining imports (free: 3 batches or 5,000 rows
  per calendar month). The CTA is an upgrade explanation, never a dead end.

### 6. Assistant

Available with pro membership or an active coach benefit; free members see a calm
feature explanation with the input disabled, not hidden, and a link to Ajustes > Plan.
There is no waitlist or request form.

- Conversation with scope statement and suggested questions.
- Answer with data range and source summary.
- Supervised action cards with **Revisar** and **Descartar**, limited to logging a meal,
  creating a routine, or adjusting a nutrition target. Revisar opens the owning screen
  prefilled; the save there is the acceptance.
- History is kept for 90 days after the last message, then hard-deleted with its content;
  only an expiry audit event remains. The member can delete it at any time.
- On the free plan the input is disabled, not hidden; the scope statement, explanation,
  and navigation stay visible.

### 7. Professional workspace

- Four tabs for trainers: Clientes, Plantillas, Invitaciones, Perfil. Nutritionists see
  three: Clientes, Invitaciones, Perfil. Plantillas is a primary destination, not a
  secondary screen.
- Invitaciones carries a pending badge and stays the durable place for past invitations.
- A coach plan row in Perfil states the plan, active-client usage against the cap, and
  any grace state. No checkout in the MVP.
- Client list with active relationships and a finalized filter without health data. On
  desktop it is a compact table with a detail panel; on mobile it becomes stacked rows.
  It must stay scannable at the 20-client cap.
- Client detail limited to granted scopes; logs are read-only and ungranted tabs do not
  exist in the DOM.
- Trainer assigns a routine snapshot from their own template; nutritionist proposes
  daily targets. Both notes are one-way, not chat.
- Invitation acceptance and relationship ending.
- No member export, no bulk download, no editing member logs, no access to the member's
  full audit trail.
- Same visual system as the member surface, not a separate "clinical" skin.

### 8. Privacy and settings

- Profile, avatar, bio, handle, units (kg/lb display), timezone, locale (`es-ES`,
  read-only in the MVP), and theme preference.
- Connected accounts, password, active sessions.
- Professional relationships and grants.
- Social privacy: profile, streak, and weekly summary visibility; blocked members;
  a preview of exactly what others see.
- Export data, delete account, and audit trail at `/app/ajustes/auditoria` (read-only
  list with date/type filters and pagination).
- Settings uses a route-per-section structure. `/app/ajustes` is a grouped menu; Perfil,
  Preferencias, Seguridad, Profesionales, Privacidad social, Plan, Datos y privacidad, and
  Auditoría are subroutes.
- Plan: current plan, what it includes, import allowance, AI availability, and a calm
  upgrade explanation. Plans are seeded demo data labeled "Plan de demostración — sin
  cobro", with no prices, checkout, or billing dates. Data export is always shown as
  available.
- Plain-language privacy summary with verifiable claims.
- Notifications at `/app/notificaciones`: a durable in-app list grouped by type, with a
  single unread count on the bell and no per-type badges. Email is sent only for
  professional invitations and security events.

### 9. Community and public profile

- Friend list ordered by name or recency, never by streak rank.
- Every viewer sees the same allowlist: training streak and this week's completed
  session count. Privacy settings still decide what is shared; plan tier never changes
  visibility.
- Friend requests as one-decision rows: accept, decline, block.
- Public profile preview uses the same layout as `/u/{handle}`.
- Visibility chips state the current setting at a glance.
- Block and report are reachable from the friend row and from a public profile.
- No feed, leaderboard, challenge, or messaging surface.

## Responsive Baseline

| Viewport | Behavior |
| --- | --- |
| 390×844 | Single column; top bar + bottom nav; cards full width; tables become stacked rows; 44 px touch targets; sticky primary actions; simplified charts with text summary. |
| 768×1024 | Icon rail or drawer; 8-column grid; 2×2 KPI tiles; two-column panels only when each column stays ≥ 320 px. |
| 1280×800+ | 256 px sidebar; 64 px top bar; 12-column grid; 1240 px content cap; 7/5 or 8/4 panel splits. |
| 1440+ | Keep the 1240 px content cap; do not stretch forms or reading text. |

Additional rules:

- Test at 200% zoom; no horizontal scrolling for primary content.
- Long Spanish labels wrap rather than truncate, unless a tooltip or accessible alternative exists.
- Bottom sheets become dialogs on desktop; dialogs trap focus and restore it on close.
- Do not hide critical actions behind hover-only interactions.

## Dark Mode

- Light is the default; the member selects light or dark explicitly in Ajustes. The system
  preference does not switch the theme automatically.
- Dark uses the same component geometry and spacing; only color roles change.
- Never auto-invert images, charts, or logos. Provide dark assets or token-aware charts.
- Elevation is expressed with lighter surfaces (`#21262E` → `#272C35`), not brighter shadows.
- Borders carry more structural weight in dark; use `border.strong` on cards.
- Test every screen in both themes before considering a feature complete.

## Accessibility Baseline

- Target WCAG 2.1 AA.
- Text contrast ≥ 4.5:1; large text and UI boundaries ≥ 3:1.
- Do not use `#877E73`, `#D98A6C`, or `#D97706` for small text in light mode; use `text.tertiary` and the accessible text roles.
- Visible focus ring on every interactive element.
- Full keyboard access to primary flows; focus trap in dialogs; restore focus on close.
- Form fields have persistent labels, helper text, and associated errors.
- Status is communicated with text/icon, not color alone.
- Charts have a text summary and accessible table alternative.
- Touch targets ≥ 44×44 px on mobile.
- Respect `prefers-reduced-motion`; the pulsing live dot and count-up animations are optional.
- Use `lang="es"` for Spanish content; tag mixed-language text correctly.
- Placeholder text is never the only instruction.

## Content and Tone

- Spanish-first UI, i18n-ready message catalogs.
- One account-level locale. The UI, assistant replies, and transactional email share the
  same Spanish catalog; there is no per-surface, per-device, or per-email language
  setting in the MVP.
- Address the member as **tú**; sentence case; short, direct sentences.
- Prefer concrete verbs: "Registrar comida", "Importar historial", "Revocar acceso".
- Explain uncertainty plainly: "Cantidad estimada. Revísala antes de guardar."
- Never diagnose, prescribe, or imply medical supervision.
- Never promise encryption, anonymity, or "medical grade" beyond what the implementation verifies.
- Format numbers with the Spanish locale (`es-ES`): `1.940 kcal`, `13,5 g`, `09/11/2026`.
- Storage is metric; members can display weight and volume in kg or lb. Distance stays
  km and waist stays cm. Imported imperial values are converted to metric and original
  units preserved in provenance.

## Do and Don't

### Do

- Use warm stone canvases, white cards, sage actions, and terracotta attention.
- Use Newsreader for page titles, section titles, and hero metrics.
- Use Geist for body, labels, controls, and tabular numbers.
- Keep the 256/64 shell and 1240 px content cap on desktop.
- Show provenance and confidence next to imported or AI-generated data.
- Keep one primary action per card or section.
- Design mobile first, then expand.
- Reuse semantic tokens; add a role before adding a one-off color.

### Don't

- Don't copy the clinical persona, telemetry, or security claims from the reference screens.
- Don't use pure black, neon mint, glassmorphism, or decorative gradients.
- Don't use terracotta for errors or color-only status.
- Don't introduce a second visual system for the professional surface.
- Don't shrink dark-mode radii or spacing.
- Don't use raw hex values in feature components.
- Don't hide revocation, export, or deletion in deep settings.
- Don't present estimates as exact measurements.

## Design Decisions

1. Name and wordmark: resolved. FitOS stays the working name, with a typographic wordmark
   in Newsreader and no custom logo mark in the MVP.
2. Icons: resolved. lucide-react at a fixed 1.5 px stroke.
3. Charts: resolved. Recharts, at most four series with direct labels, semantic token
   colors, a table alternative, and no pattern fills. The final data-viz scale values
   remain an implementation detail.
4. Professional density: resolved. Compact table with a detail panel on desktop and
   stacked rows on mobile.
5. Imagery: resolved. No stock photography; typographic empty states with restrained
   illustration and the sage wash.
6. Sage wash: resolved. Header and empty-state hero only; all other cards are flat.
7. Theme selection is explicit in Ajustes, with light as the default. Dark is in scope and
   is the first descope if the schedule slips.
8. High-contrast theme: resolved. Not in the MVP; light and muted dark only.
9. Streak badge: resolved. Weeks only, no progress ring. Current-week progress appears in
   the detail sheet.
10. Avatar policy: resolved. Generated initials only; photo upload with moderation is
    deferred.

## Changelog

- **v2.1 (2026-12-06) — Staged destinations.** The four member destinations are the target
  shell. A destination ships only once it has behavior: propose 01 shows Hoy, Entreno and
  Progreso, and Nutrición joins with propose 10, with no disabled placeholder. The logger
  hides the bottom bar while a session is a draft. No palette or typography change.
- **v2.0 (2026-11-09) — Navigation contract.** Resolves the shell seams between web and
  mobile: desktop sidebar gains a Herramientas group, tablet commits to an icon rail,
  the mobile top bar is capped at three trailing controls with no text badge, Hoy
  compresses its domain tiles to a 3-up strip, one segmented control per screen, and
  trainers get Plantillas as a tab. Adds shell invariants, navigation state rules, and
  future-screen navigation invariants. No palette or typography change.

- **v1.9 (2026-11-09) — Language contract.** Declares one account-level locale shared by
  the UI, assistant replies, and transactional email. Spanish ships alone; onboarding
  does not ask for a language, and Ajustes shows a read-only **Idioma** row. No palette
  or layout change.
- **v1.8 (2026-11-09) — Release-readiness split.** Keeps the fixed Hoy domain tiles in the
  empty state and replaces the duplicate navigation rows with a single **Importar**
  action. Separates local-MVP decisions from pre-release legal and security gates. No
  palette or typography change.
- **v1.7 (2026-11-09) — Consistency pass.** Makes theme selection explicitly member-chosen
  with no automatic system switch, keeps the Hoy header and domain tiles visible in the
  empty state, and aligns import fixtures with the included MyFitnessPal adapter. Clarifies
  no-automatic-retry wording, assistant plan gating, grace visibility, notification events,
  export/deletion coverage, and the operator email as the only operator data path. No
  palette or typography change.
- **v1.6 (2026-11-09) — Design decisions closed.** Fixes the FitOS name with a typographic
  wordmark, lucide-react icons, Recharts with a four-series cap and table fallback, a
  compact professional table, no stock photography, sage wash only on the Hoy header and
  empty-state hero, two themes, and a weeks-only streak badge. No palette or typography
  change.
- **v1.5 (2026-11-09) — Assistant, export, and plan alignment.** Assistant conversations
  are hard-deleted after 90 days, keeping only an expiry audit event. Free members get an
  explanation with a Plan link, no waitlist. Export covers the member's own social graph,
  reports they filed, and assistant text plus action state. Seeded plans show entitlements
  only, labeled as demo data with no prices. No palette or typography change.
- **v1.4 (2026-11-09) — Trust and safety alignment.** Adds the moderation-report model:
  operator email, out-of-band triage, `open`/`actioned`/`dismissed` states, a public-profile
  snapshot retained for 12 months, and anonymization on account deletion. Sets profile and
  handle rate limits, friend-request and report throttles, and a config-flagged
  public-profile gate. Avatars are generated initials only. No palette or typography
  change.
- **v1.3 (2026-11-09) — Streak alignment.** Makes weekly training consistency the only
  streak and the only shareable one; removes the private nutrition and progress streaks.
  Weeks run Monday–Sunday in the member's timezone, a session counts from its start time,
  a missed week resets the streak, deleted or reverted sessions recompute immediately, and
  the weekly target is locked at each week's start. The Hoy badge counts completed weeks
  only; the current-week progress ring is out. No palette or typography change.
- **v1.2 (2026-11-09) — Decision alignment.** Removes global search and the sync/status
  pill from the top bar and adds a conditional “Revisión pendiente” badge (superseded in
  v2.0 by the bell dot). Fixes the Hoy
  header and three domain tiles, reorders the default modules, and moves routine duration
  to detail only. Assistant cards use `Revisar` and `Descartar`. Adds the auditoría route,
  kg/lb display preference, and plan-neutral social visibility. No palette or typography
  change.
- **v1.1 (2026-11-09) — Hoy and social alignment.** Marks Hoy as read-only with navigation and layout customization only; adds the streak badge, visibility chips, friend rows, and the community/public-profile screen pattern. No palette or typography change.
- **v1 (2026-11-09) — Mineral Wellness.** Replaces Warm precision v0. Adopts the updated Stitch set: `#FAF6F0` canvas, `#4D6E4A` sage, `#D98A6C`/`#9E5538` terracotta, Newsreader + Geist, 256 px sidebar, 64 px top bar, 20 px cards. Adds the muted dark theme (`#1F232A`, `#7AA077`, `#B5967F`). Normalizes light shell drift and marks the bright mint dark variant as superseded. Defines measured contrast and forbids clinical/security claims from the mock content.
- **v0 — Warm precision (superseded).** Provisional palette and layout used before the updated reference set; retained only as history.
