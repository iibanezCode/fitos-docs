---
name: FitOS Nature
status: active
version: "3.0"
supersedes: Mineral Wellness v2.1
lastUpdated: "2026-12-13"
themes:
  default: light
  supported:
    - light
    - dark
  selection: explicit member choice kept in a cookie, no automatic system mode
description: A warm, tactile wellness system for member-owned fitness and nutrition data. Wood-toned light theme without whites, warm charcoal dark theme, sage action color, terracotta attention color, Fraunces headings and figures, Figtree text and controls, carved content and raised actions.
designAssets:
  sourceOfTruth:
    - DESIGN.md (this document)
    - fitos-web app/design/tokens.css (color roles, shadows and scrim per theme)
    - fitos-web app/design/scale.css (theme-independent tokens)
    - fitos-web app/ui/ and the /app/design catalog page (component look and variants)
  approvedMockups:
    - assets/design-overhaul-inventario/maquetas/01-hoy-madera-charcoal.html (Hoy, shell and depth recipes; approved 2026-12-12)
    - assets/design-overhaul-inventario/maquetas/03-logo.html (logo lockup, mark and small mark; approved 2026-12-12)
    - assets/design-overhaul-inventario/maquetas/04-progreso-graficos.html (Progreso charts, number-first views, weight goal sheet, desktop; approved 2026-12-12)
    - assets/design-overhaul-inventario/maquetas/05-chat-asistente.html (assistant chat; approved 2026-12-12)
    - assets/design-overhaul-inventario/maquetas/06-estados-y-errores.html (error, loading and Caddy pages; approved 2026-12-12)
  logo:
    - assets/design-overhaul-inventario/logo/ (fitos-lockup, fitos-mark, fitos-mark-small and fitos-app-icon, light and dark, text converted to paths)
  historical:
    - input_discovery/stitch_fitos_wellness_hub/ (Mineral Wellness source of truth for v1 to v2.1; history only, not a source for v3.0)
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
    - input_discovery/stitch_fitos_wellness_hub/*/code.html and the mineral_wellness and mineral_nocturnal_muted DESIGN.md files (superseded by v3.0)
    - input_discovery/stitch_fitos_wellness_hub/nocturnal_mineral/DESIGN.md
    - dashboard_general_mineral_wellness_limpio_2 (bright mint dark palette)
  pendingConcepts: fitos-web docs/design/concepts/nature-overhaul/ holds the gated concepts of propose nature-overhaul; concepts 01 to 04 are already listed in generatedConcepts and each later one is added with its acceptance date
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
    - fitos-web docs/design/concepts/13a/concept-01.html (propose 13a: professional Clientes list with active and finalized filters, search by name, scope chips and the 20-client limit, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-14; passes the design gates)
    - fitos-web docs/design/concepts/13a/concept-02.html (propose 13a: read-only client file with tabs only for the granted scopes and the access-not-granted and access-withdrawn states, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-14; passes the design gates)
    - fitos-web docs/design/concepts/13a/concept-03.html (propose 13a: Ajustes collaboration section with the invite form, invitations, relations, revoke confirmation and the audit list, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-14; passes the design gates)
    - fitos-web docs/design/concepts/13a/concept-04.html (propose 13a: professional Invitaciones with accept, decline, the different-email confirmation and the limit message, plus empty, loading, error and saved states; 390 and 1280 px, light and dark; accepted 2026-12-14; passes the design gates)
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
    - fitos-web docs/design/concepts/nature-overhaul/concept-01.html (propose nature-overhaul: error, not-found, loading and proxy pages; 390 and 1280 px, light and dark; built from mockup 06, accepted 2026-12-12)
    - fitos-web docs/design/concepts/nature-overhaul/concept-02.html (propose nature-overhaul: Hoy with the Entreno, Nutrición and Progreso cards, the weight sparkline and goal, today's sessions, the empty, loading and error states, the card variants and the streak dialog; 390 and 1280 px, light and dark; built from mockup 01 v2, accepted 2026-12-12)
    - fitos-web docs/design/concepts/nature-overhaul/concept-03.html (propose nature-overhaul: Progreso > Cuerpo with the weight goal, Entreno, the goal sheet to set and to change or remove, the reached goal, no goal, no measurements, the measurement sheet, the saved goal, loading and error; 390 and 1280 px, light and dark; built from mockup 04 v2, accepted 2026-12-12)
    - fitos-web docs/design/concepts/nature-overhaul/concept-04.html (propose nature-overhaul: Asistente chat with facts, sources and the proposal card, the conversation list as its own mobile view, empty, loading, error, pending reply, degraded reply, the Descartar dialog, the resolved proposals and the off state; 390 and 1280 px, light and dark; built from mockup 05, accepted 2026-12-12)
colors:
  light:
    bg-canvas: "#C8AC86"
    bg-canvas-muted: "#BDA079"
    surface-card: "#C3A983"
    surface-muted: "#BB9F79"
    surface-raised: "#D6BD97"
    surface-sunken: "#B39771"
    text-primary: "#241809"
    text-secondary: "#33241A"
    text-tertiary: "#483621"
    border-subtle: "#AE936E"
    border-strong: "#6B5334"
    action-primary: "#44603D"
    action-hover: "#3A5334"
    action-text: "#2D462A"
    on-action: "#F1EBDD"
    action-soft: "#AEBB92"
    action-pill: "#B9C49F"
    attention: "#8D4729"
    attention-text: "#6C2F11"
    attention-soft: "#D6A97F"
    caution: "#69400A"
    caution-soft: "#D9B27A"
    danger: "#7F1616"
    focus-ring: "#2F4A2B"
  dark:
    bg-canvas: "#262723"
    bg-canvas-muted: "#1F201D"
    surface-card: "#1B1C19"
    surface-muted: "#20211E"
    surface-raised: "#33352F"
    surface-sunken: "#151613"
    text-primary: "#F0EADC"
    text-secondary: "#B6B09E"
    text-tertiary: "#A29C8C"
    border-subtle: "#3A3B35"
    border-strong: "#7E7F76"
    action-primary: "#8DB087"
    action-hover: "#9CC096"
    action-text: "#A9CCA3"
    on-action: "#16200F"
    action-soft: "#2F3A2E"
    action-pill: "#2A3529"
    attention: "#E0916F"
    attention-text: "#E6A88B"
    attention-soft: "#3A2E25"
    caution: "#D3B87A"
    caution-soft: "#3A3327"
    danger: "#FFB4AB"
    focus-ring: "#A9CCA3"
typography:
  display:
    fontFamily: Fraunces
    fontWeight: "500"
  heading:
    fontFamily: Fraunces
    fontWeight: "500"
  body:
    fontFamily: Figtree
    fontWeight: "400"
  label:
    fontFamily: Figtree
    fontWeight: "600"
  numeric:
    fontFamily: Fraunces
    fontWeight: "500"
    fontFeature: "tabular-nums"
  tabular:
    fontFamily: Figtree
    fontWeight: "500"
    fontFeature: "tabular-nums"
rounded:
  xs: 0.25rem
  sm: 0.375rem
  md: 0.625rem
  lg: 0.875rem
  xl: 1.25rem
  2xl: 1.5rem
  full: 9999px
spacing:
  xs: 0.25rem
  sm: 0.5rem
  md: 1rem
  lg: 1.5rem
  xl: 2.5rem
  xxl: 4rem
depth:
  content: carved
  actions: raised
  page: flat
breakpoints:
  mobile: 390px
  tablet: 768px
  desktop: 1024px
  wide: 1440px
---

# FitOS Design System — Nature

## Overview

**Nature** is the visual direction for FitOS since v3.0. It replaces **Mineral Wellness**
(v1 to v2.1), which replaced the provisional "Warm precision" v0.

The system reads like a well-made object of wood rather than a clinical telemetry console
or a gym app: a light theme in wood tones without whites, a warm charcoal dark theme, sage
for action and positive state, terracotta for attention and estimates, Fraunces for
headings and figures, and Figtree for everything operational. Content is carved into the
surface and actions float above it.

Core principles:

1. **Grounded, not clinical.** Warm wood and charcoal surfaces, soft depth, natural accents.
2. **Editorial hierarchy.** Fraunces carries titles and figures; Figtree carries text and controls.
3. **Number first.** A view leads with the current value; the chart gives its context.
4. **Depth has meaning.** Carved surfaces hold content; raised surfaces can be pressed.
5. **Quiet precision.** Numbers are exact and aligned; detail is progressively disclosed.
6. **Member-owned.** Privacy, export, and revocation are first-class screens, not buried settings.
7. **Uncertainty is visible.** Estimates, low confidence, and imported data are labelled.
8. **One system.** One component layer for every screen, phone to desktop, light and dark.

## Source of Truth and Precedence

The visual source is this document together with the tokens and the component layer of
`fitos-web`. When they disagree, use this precedence:

1. **This document** — roles, rules, and decisions.
2. **`app/design/tokens.css` and `app/design/scale.css`** — the values actually rendered.
3. **`app/ui/` and the `/app/design` catalog** — the look of each component and variant.
4. **Accepted gated concepts** (`generatedConcepts`) and, for propose `nature-overhaul`,
   the approved mockups (`approvedMockups`) — composition and visual weight.
5. Everything else — historical input.

The Stitch set in `input_discovery/stitch_fitos_wellness_hub/` was the source for v1 to
v2.1. It is history now: it is not a source for color, type, depth or components, and no
Stitch output is used to decide the design. Changes are made in CSS and code against this
document.

## Reference Content Is Not Product Scope

The historical Stitch screens depict a clinical performance director ("Dr. Alex Vance",
HRV, TSS, CGM, glucose, micronutrients, multiple live sources, "FitOS Engine v2.4"). That
persona is **mock content**. The MVP member remains an autonomous general-public user.
The same applies to any mockup: it validates components and composition, not product scope.

Never implement, because a reference screen shows it:

- Wearable/CGM sync, HRV, strain/TSS, glucose, or micronutrient telemetry.
- Clinical titles, diagnoses, "prescription" language, or medical-grade claims.
- Multiple "live sources" or a background sync engine that does not exist.
- Zero-knowledge, end-to-end encryption, "E2EE v4.1", or "medical grade" claims unless the implementation and a review actually support them.

Privacy screens must describe the **real** security model: Argon2id password hashing, `HttpOnly` session cookies, private object storage with time-limited access, backend authorization checks, audit events, and scoped professional grants. No marketing claim may exceed the implementation.

## Design Stability Contract

The direction is confirmed. Execution details may still be refined, but changes must not be ad hoc.

### Stable

- Semantic token roles and their meaning.
- Light and dark themes with the same component geometry.
- Accessibility rules: contrast, focus visibility, keyboard access, touch targets, non-color status.
- Responsive breakpoints and mobile behavior.
- Information hierarchy, provenance, and uncertainty rules.
- Fraunces for headings and figures; Figtree for text and controls.
- Carved content and raised actions.
- One shared component layer (`app/ui/`).

### Refinable without a new direction

- Exact hex values within the same wood/charcoal/sage/terracotta family, after a new contrast measurement.
- Spacing rhythm, shadow depth, motion timing, and component micro-layout.
- Chart styling within the own-SVG chart family.
- Screen composition, as long as hierarchy and provenance rules survive.

### Requires a versioned decision

- Replacing the serif/sans pairing (v3.0 replaced Newsreader + Geist with Fraunces + Figtree).
- Replacing the carved/raised depth system.
- Moving to a high-contrast, neon, or clinical visual language.
- Dropping dark mode or adding an automatic theme.
- Introducing a second design system or component layer, including for the professional surface.

### Implementation rule

- Feature code consumes **tokens and `app/ui/` components**, never raw hex, `rgb()` or `rgba()` values.
- A palette change is a theme-layer change plus a contrast and visual pass, not a feature rewrite.
- Feature specs reference roles (`action-primary`, `attention-text`), not colors.
- Update this document and its changelog when the system changes.

## Token Architecture

| Layer | Where | Contents | Stability |
| --- | --- | --- | --- |
| Theme tokens | `app/design/tokens.css` | The 24 color roles, the `--shadow-*` recipes and `--scrim`, with identical names in light and dark. | Stable contract |
| Scale tokens | `app/design/scale.css` | Fonts, type scale, radii, spacing, control heights, icon sizes, motion (durations and easings), z-index layers. Theme-independent. | Stable contract |
| Base | `app/design/base.css` | Element defaults, focus ring, `sr-only`, reduced-motion rule. | Mostly stable |
| Components | `app/ui/` with `app/ui/ui.css` | `ui-*` classes for every shared component and variant. | Stable API |
| Feature CSS | each feature folder | Layout only: grids, gaps, order, widths. | Free |

- Every theme block in `tokens.css` defines the same names. `tests/tokens.test.ts` pins
  the 24 roles as 6-digit hex values in `:root` and `.dark`, the documented contrast
  pairs, and the same shadow and scrim names in both themes.
- Feature CSS consumes tokens only: no hex, `rgb()`, `rgba()` or literal shadow in a
  feature file. A value that is missing becomes a token first.
- Feature CSS never defines buttons, fields, dialogs, cards, chips or other component
  looks; those live in `ui.css` (see *Components*).
- Components never branch on theme; the active theme (`data-theme` on `<html>`) swaps the token values.

## Color

The light theme is **wood**: every surface is a wood tone, with no white surface or white
text. The dark theme is **warm charcoal**. Sage (`action-*`) marks action and positive
state; terracotta (`attention-*`) marks attention and estimates. The values were measured
on 2026-12-12 (84 WCAG pairs, 0 failures; see *Measured contrast*).

### Light theme — wood (default)

| Role | Value | Use |
| --- | --- | --- |
| `bg-canvas` | `#C8AC86` | Page background; flat. |
| `bg-canvas-muted` | `#BDA079` | Sidebar and rail background. |
| `surface-card` | `#C3A983` | Carved content: cards, wells, lists, chart wells, fields. |
| `surface-muted` | `#BB9F79` | Table headers and hover fills, with neutral text only. |
| `surface-raised` | `#D6BD97` | Raised actions: buttons, bottom navigation, sheets, chips, tooltips. |
| `surface-sunken` | `#B39771` | Meter and ring tracks, skeletons, inactive fills. **No text.** |
| `text-primary` | `#241809` | Headings, figures and primary text. |
| `text-secondary` | `#33241A` | Metadata, descriptions, inactive navigation. |
| `text-tertiary` | `#483621` | Small auxiliary text, axis labels, neutral chart series. |
| `border-subtle` | `#AE936E` | Dividers and chart grid lines. Decorative only. |
| `border-strong` | `#6B5334` | Outline of fields and controls (3:1). |
| `action-primary` | `#44603D` | Primary button fill, meter fill, chart series 1. |
| `action-hover` | `#3A5334` | Hover and pressed primary fill. |
| `action-text` | `#2D462A` | Sage text and links. |
| `on-action` | `#F1EBDD` | Text and icons on a sage or terracotta fill. |
| `action-soft` | `#AEBB92` | Selected rows, positive tint. |
| `action-pill` | `#B9C49F` | Positive or active chips. |
| `attention` | `#8D4729` | Terracotta fills, dots, goal line, bell count. **Never text.** |
| `attention-text` | `#6C2F11` | Terracotta text: estimates, review labels, goal label. |
| `attention-soft` | `#D6A97F` | Estimate and review backgrounds. |
| `caution` | `#69400A` | Caution text, icons and chart series 3. |
| `caution-soft` | `#D9B27A` | Caution background. |
| `danger` | `#7F1616` | Errors and destructive actions. |
| `focus-ring` | `#2F4A2B` | Focus ring. |

### Dark theme — warm charcoal

| Role | Value | Use |
| --- | --- | --- |
| `bg-canvas` | `#262723` | Page background; flat. |
| `bg-canvas-muted` | `#1F201D` | Sidebar and rail background. |
| `surface-card` | `#1B1C19` | Carved content: cards, wells, lists, chart wells, fields. |
| `surface-muted` | `#20211E` | Table headers and hover fills. |
| `surface-raised` | `#33352F` | Raised actions: buttons, bottom navigation, sheets, chips, tooltips. |
| `surface-sunken` | `#151613` | Meter and ring tracks, skeletons, inactive fills. **No text.** |
| `text-primary` | `#F0EADC` | Headings, figures and primary text. |
| `text-secondary` | `#B6B09E` | Metadata, descriptions, inactive navigation. |
| `text-tertiary` | `#A29C8C` | Small auxiliary text, axis labels, neutral chart series. |
| `border-subtle` | `#3A3B35` | Dividers and chart grid lines. Decorative only. |
| `border-strong` | `#7E7F76` | Outline of fields and controls (3:1). |
| `action-primary` | `#8DB087` | Primary button fill, meter fill, chart series 1. |
| `action-hover` | `#9CC096` | Hover and pressed primary fill. |
| `action-text` | `#A9CCA3` | Sage text and links. |
| `on-action` | `#16200F` | Text and icons on a sage or terracotta fill. |
| `action-soft` | `#2F3A2E` | Selected rows, positive tint. |
| `action-pill` | `#2A3529` | Positive or active chips. |
| `attention` | `#E0916F` | Terracotta fills, dots, goal line, bell count. **Never text.** |
| `attention-text` | `#E6A88B` | Terracotta text: estimates, review labels, goal label. |
| `attention-soft` | `#3A2E25` | Estimate and review backgrounds. |
| `caution` | `#D3B87A` | Caution text, icons and chart series 3. |
| `caution-soft` | `#3A3327` | Caution background. |
| `danger` | `#FFB4AB` | Errors and destructive actions. |
| `focus-ring` | `#A9CCA3` | Focus ring. |

Rules:

- **No text on `surface-sunken`.** It is only for tracks, skeletons and inactive fills.
- **`border-strong` is the outline of fields and controls.** `border-subtle`, carved
  shadows and raised shadows never count as an accessible boundary.
- **Colored text uses the text roles.** Sage text is `action-text`, terracotta text is
  `attention-text`. `action-primary` and `attention` are fills only (buttons, series,
  dots, meters).
- Colored text (`action-text`, `attention-text`, `danger`) sits on `bg-canvas`,
  `surface-card`, `surface-raised` or its own soft fill, not on `surface-muted`.
- Primary buttons are solid `action-primary` with `on-action` text (5.9:1 light, 7.0:1 dark).
- Terracotta is an attention signal, not an error color. Errors use `danger`.
- Never communicate status with color alone; pair with text or an icon.
- No gradients on base surfaces and no wash behind text. Depth comes from the carved and
  raised recipes (see *Shape and Elevation*), not from tints.

### Data visualization

| Series | Light | Dark | Meaning |
| --- | --- | --- | --- |
| 1 | `action-primary` `#44603D` | `action-primary` `#8DB087` | Primary trend: weight trend, volume, calories, main metric. |
| 2 | `attention` `#8D4729` | `attention` `#E0916F` | Comparison or secondary metric. |
| 3 | `caution` `#69400A` | `caution` `#D3B87A` | Estimates or caution. |
| 4 | `text-tertiary` `#483621` | `text-tertiary` `#A29C8C` | Optional fourth series, neutral. |
| Goal | `attention`, dashed | `attention`, dashed | Weight goal line, labelled «Meta N kg» in `attention-text`. |
| Raw points | `text-secondary`, dimmed | `text-secondary`, dimmed | Individual measurements behind a trend. |
| Grid | `border-subtle` | `border-subtle` | Grid lines; decorative. |
| Track | `surface-sunken` | `surface-sunken` | Meter and ring background. |

Every series color reaches 3:1 on the carved chart well (`surface-card`): series 1
3.1:1 / 7.1:1, series 2 3.0:1 / 6.9:1, series 3 4.0:1 / 8.9:1, series 4 5.1:1 / 6.3:1
(light / dark). Charts cap at four series. Use semantic tokens and direct labels; no
pattern fills. Dash variation is reserved for the goal line, never for a series. Any
chart too dense for four series falls back to the accessible table.

### Measured contrast

WCAG 2.x ratios measured on the final palette (2026-12-12). Minimum 4.5:1 for text and
3:1 for UI components and chart marks (WCAG 1.4.11). All 84 pairs pass.

| Pair | Light | Dark | Minimum |
| --- | --- | --- | --- |
| `text-primary` on `bg-canvas` | 8.02 | 12.53 | 4.5 (text) |
| `text-secondary` on `bg-canvas` | 6.89 | 6.94 | 4.5 (text) |
| `text-tertiary` on `bg-canvas` | 5.32 | 5.49 | 4.5 (text) |
| `text-primary` on `surface-card` | 7.71 | 14.27 | 4.5 (text) |
| `text-secondary` on `surface-card` | 6.62 | 7.90 | 4.5 (text) |
| `text-tertiary` on `surface-card` | 5.11 | 6.25 | 4.5 (text) |
| `text-primary` on `surface-muted` | 6.90 | 13.49 | 4.5 (text) |
| `text-secondary` on `surface-muted` | 5.93 | 7.47 | 4.5 (text) |
| `text-tertiary` on `surface-muted` | 4.57 | 5.91 | 4.5 (text) |
| `text-primary` on `surface-raised` | 9.58 | 10.35 | 4.5 (text) |
| `text-secondary` on `surface-raised` | 8.23 | 5.73 | 4.5 (text) |
| `text-tertiary` on `surface-raised` | 6.35 | 4.54 | 4.5 (text) |
| `action-text` on `bg-canvas` | 4.80 | 8.49 | 4.5 (text) |
| `attention-text` on `bg-canvas` | 4.73 | 7.40 | 4.5 (text) |
| `danger` on `bg-canvas` | 4.78 | 8.85 | 4.5 (text) |
| `action-text` on `surface-card` | 4.61 | 9.66 | 4.5 (text) |
| `attention-text` on `surface-card` | 4.54 | 8.43 | 4.5 (text) |
| `danger` on `surface-card` | 4.60 | 10.08 | 4.5 (text) |
| `action-text` on `surface-raised` | 5.73 | 7.01 | 4.5 (text) |
| `attention-text` on `surface-raised` | 5.64 | 6.11 | 4.5 (text) |
| `danger` on `surface-raised` | 5.71 | 7.31 | 4.5 (text) |
| `on-action` on `action-primary` | 5.92 | 6.97 | 4.5 (text) |
| `on-action` on `action-hover` | 7.16 | 8.33 | 4.5 (text) |
| `text-primary` on `action-soft` | 8.53 | 9.92 | 4.5 (text) |
| `text-primary` on `action-pill` | 9.47 | 10.68 | 4.5 (text) |
| `attention-text` on `attention-soft` | 4.79 | 6.47 | 4.5 (text) |
| `text-primary` on `attention-soft` | 8.14 | 10.96 | 4.5 (text) |
| `caution` on `caution-soft` | 4.53 | 6.48 | 4.5 (text) |
| `text-primary` on `caution-soft` | 8.76 | 10.40 | 4.5 (text) |
| `border-strong` on `surface-card` | 3.20 | 4.23 | 3 (UI) |
| `border-strong` on `bg-canvas` | 3.33 | 3.71 | 3 (UI) |
| `border-strong` on `surface-raised` | 3.98 | 3.07 | 3 (UI) |
| `focus-ring` on `bg-canvas` | 4.54 | 8.49 | 3 (UI) |
| `focus-ring` on `surface-card` | 4.37 | 9.66 | 3 (UI) |
| `focus-ring` on `surface-raised` | 5.43 | 7.01 | 3 (UI) |
| `action-primary` on `surface-card` | 3.12 | 7.09 | 3 (UI) |
| `action-primary` on `bg-canvas` | 3.25 | 6.22 | 3 (UI) |
| `attention` on `surface-card` | 3.04 | 6.89 | 3 (UI) |
| `attention` on `bg-canvas` | 3.16 | 6.05 | 3 (UI) |
| `text-tertiary` on `surface-card` | 5.11 | 6.25 | 3 (UI) |
| `action-primary` (series) on `surface-card` | 3.12 | 7.09 | 3 (UI) |
| `attention` (series) on `surface-card` | 3.04 | 6.89 | 3 (UI) |

Shadows and the scrim are not solid colors and are judged visually. Re-measure whenever a
color token changes; `tests/tokens.test.ts` keeps the documented pairs. Target WCAG 2.1
AA: 4.5:1 for normal text, 3:1 for large text, UI boundaries and chart marks.

## Typography

**Fraunces** (Google Fonts, variable) for headings and figures. **Figtree** for text,
labels and controls. Both load with `next/font/google` in `app/layout.tsx` and expose the
CSS variables `--font-fraunces` and `--font-figtree`; `scale.css` maps them to
`--font-display` (Fraunces, then Georgia, serif) and `--font-body` (Figtree, then
system-ui, sans-serif). Geist and Newsreader are retired and no longer imported.

| Style | Family | Size / line height | Weight | Use |
| --- | --- | --- | --- | --- |
| Hero number | Fraunces | 56 / 56 desktop, 48 / 48 mobile, tabular | 500 | Current value of a Stat, kcal of the day. |
| Page title (H1) | Fraunces | 32 / 38 desktop, 28 / 32 mobile | 500 | Page title, one per screen. |
| Section title (H2) | Fraunces | 22 / 28 | 500 | Major sections, dialog and sheet titles. |
| Card title | Fraunces | 19 / 24 | 500 | Card and panel titles. |
| Figure | Fraunces | 17–20 / 1.1, tabular | 500 | List values, tooltip values, ring labels, assistant facts. |
| Body | Figtree | 15 / 22 | 400 | Default text. |
| Body small | Figtree | 13 / 18 | 400–500 | Metadata, helper text, meter labels. |
| Label | Figtree | 14 / 20 | 600 | Buttons, field labels, segmented options. |
| Caption | Figtree | 12 / 16 | 500 | Units, axis labels, chips, table headers. |
| Eyebrow | Figtree | 11 / 14, `0.08em` tracking, uppercase | 600 | Section eyebrows only. |
| Tabular number | Figtree | 13–15 / 20, `tabular-nums` | 500 | Table cells, set rows, inline aligned figures. |

The sizes are tokens in `scale.css` (`--text-hero`, `--text-h1`, `--text-h2`,
`--text-title`, `--text-figure`, `--text-body`, `--text-small`, `--text-label`,
`--text-caption`, `--text-eyebrow`); feature CSS does not set font sizes in pixels.

Rules:

- Figures use Fraunces with `font-variant-numeric: tabular-nums`; a unit next to a figure
  is Figtree in `text-secondary` at caption or body-small size.
- Dense tables and figures inside running text use Figtree with `tabular-nums`.
- Mobile reduces the page title and the hero number by one step; body copy stays at
  15 px, with 12–13 px reserved for metadata, units and captions.
- Spanish copy uses sentence case. Reserve uppercase for short eyebrows.
- Do not use italic except for a deliberate editorial emphasis, never for form labels or data.
- Maximum reading width ~68 characters.

## Identity and Metadata

- **Logo.** A growth ring with a Fraunces **F** inside: a sage arc (progress) and a
  terracotta dot (where you are), on a faint ink ring. The SVG files have the text
  converted to paths and exist in light and dark: `fitos-lockup`, `fitos-mark`,
  `fitos-mark-small` and `fitos-app-icon`.
- **Lockup** (mark plus the Fraunces wordmark, «Fit» in `text-primary` and «OS» in
  `action-primary`): desktop sidebar and the root error pages.
- **Compact mark** (ring and F only): mobile top bar, tablet rail, the auth screens and
  login, the public profile, assistant avatar and `global-error`. At 32 px or less use `fitos-mark-small`: heavier stroke and no dot.
- The logo has an accessible name «FitOS» where it stands alone; next to a visible
  «FitOS» it is decorative.
- **Favicon:** `app/icon.svg`, a light Fraunces F on a rounded sage square, with a dark
  variant. The ring with the F is for the shell, the lockup and the app icon, not the favicon.
- **Apple touch icon:** the approved app icon (`fitos-app-icon`).
- **Viewport and theme color:** `viewport-fit=cover` with safe-area insets honored by the
  shell; `color-scheme` matches the active theme; `theme-color` is `#C8AC86` in light and
  `#262723` in dark (each theme's `bg-canvas`).
- No web manifest.

## Layout

### Shell at every size

- **Top bar:** flat on the canvas, 64 px. The trailing controls are, in this order,
  **Asistente**, **Comunidad**, the **bell** with a single unread count, and the
  **profile avatar** that opens Ajustes; each is at least 44 px with an accessible name
  (NAV-R01). No global search, no sync or status pill, no text badge.
- **No duplicated title.** When the page renders its own `h1` (through `PageHeader`), the
  top bar shows no section title. Nested routes show a back link on the left.
- **Cerrar sesión** lives only at the end of Ajustes, as a secondary button without
  confirmation. The shell and the page footers carry no sign-out control.
- The shell stays mounted while a route loads or the session is revalidated; loading and
  errors render inside the content area (see *Empty, loading, and error states*).

### Desktop (≥ 1024 px)

- Fixed sidebar: **256 px**, full height, `bg-canvas-muted`, separated from the content
  by a 1 px inset line. The **logo lockup** sits at the top, then the four primary
  destinations. The active destination is carved (`surface-card` with `--shadow-carved`)
  in `text-primary`; inactive ones are `text-secondary`.
- Top bar offset by the sidebar; content padding 32 px, inner max-width **1240 px**,
  12-column grid with 24 px gutters.
- Common composition: a row of Stat cards, then a 7/5 or 8/4 split for primary and
  secondary panels. Card padding 20–24 px; section gap 20–32 px.

### Tablet (768–1023 px, at least 600 px tall)

- **Icon rail** (76 px) with the **compact mark** at the top and the four primary
  destinations; the active one is carved. Labels appear as a `Tooltip` on hover and
  focus; every icon has an accessible name. No drawer.
- Content uses an 8-column grid, 24 px margins, 20 px gutters; Stat cards go 2×2;
  two-column panels stack or go 1:1.
- Viewports shorter than 600 px use the mobile shell even at tablet width, so landscape
  phones keep the bottom navigation.

### Mobile (< 768 px)

- Top bar with the **compact mark** (or a back link) on the left and the four trailing
  controls; their text labels are visually hidden below 480 px.
- **Floating bottom navigation** with four destinations: **Hoy, Entreno, Nutrición,
  Progreso**. It is a raised pill (`surface-raised`, `--shadow-raised`, `--radius-2xl`)
  inset 12 px from the sides and 12 px plus `env(safe-area-inset-bottom)` from the
  bottom, on its own layer (`--z-nav`). The active tab is carved with `text-primary`
  and exposes `aria-current="page"`; inactive tabs are `text-secondary`. The content
  reserves bottom padding for the bar and the safe area.
- Single column, 16 px margins and gutters; cards full width, 16–20 px padding.
- Tables become stacked definition rows with visible labels.
- Sticky primary action on long forms (`ActionBar`), with safe-area padding.
- Charts simplify: fewer ticks, one series highlighted, the number and the text summary
  always visible.

### Shell invariants

These are non-negotiable; `docs/information-architecture.md` owns the full rule set.

- Four primary destinations maximum for members; four for trainers, three for
  nutritionists.
- Global tools never take a tab and always have one canonical entry per viewport;
  Asistente and Comunidad live in the top bar.
- One segmented control per screen; range and filter controls are buttons or sheets.
- Top bar: the four NAV-R01 controls and no text badges.
- Each tab preserves its stack and scroll; in-tab state is URL-addressable.
- Focused flows hide the bottom navigation; list/detail keeps it; back restores the exact
  state.

### Breakpoints

- The breakpoints are **768 px** (tablet) and **1024 px** (desktop), plus the rail's
  **600 px** minimum height; `app/shell/breakpoints.ts` holds the same values.
- Feature and component CSS use only these: `min-width: 768px`, `min-width: 1024px`, their
  complements `max-width: 767px` and `max-width: 1023px`, and `min-height: 600px` for the
  shell. 390 and 1440 px are design and test viewports, not breakpoints. Media queries
  cannot read CSS variables, so these values stay literal and are checked by tests.

### Spacing

4 px base scale: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64.

- Card padding: 16 px mobile, 20–24 px desktop.
- Section gap: 24 px mobile, 32 px desktop.
- Form field gap: 16 px; group gap: 24 px.
- Dense list rows: 44–52 px.

## Shape and Elevation

### Radii

| Token | Value | Use |
| --- | --- | --- |
| `--radius-xs` | 4 px | Checkboxes, tiny tags. |
| `--radius-sm` | 6 px | Table cells, small inner elements. |
| `--radius-md` | 10 px | Tooltips, skeleton lines, inner rows. |
| `--radius-lg` | 14 px | Buttons, fields, navigation items, segmented options. |
| `--radius-xl` | 20 px | Cards, wells, callouts, dialogs. |
| `--radius-2xl` | 24 px | Floating bottom navigation, top corners of bottom sheets. |
| `--radius-full` | 9999 px | Chips, badges, avatars, meters, toggles, icon buttons. |

- Do not mix radii inside one component group; geometry is the same in both themes.
- No literal radius in feature or component CSS; use the tokens.

### Depth system

Depth is **soft** and carries meaning: **content is carved, actions float.**

| Level | Recipe | Surface | Used by |
| --- | --- | --- | --- |
| **Flat** | No shadow. | `bg-canvas`, `bg-canvas-muted` | Page background, top bar, sidebar, page sections. |
| **Carved** (inset) | Dark inset shadow from the top left plus a light rim at the bottom right. | `surface-card` | Data cards, wells, lists, chart wells, fields, the assistant's answers, the active navigation tab, the segmented track. |
| **Carved small** | The same recipe, tighter. | `surface-sunken` or `surface-card` | Meter and ring tracks, skeletons, the sheet grab handle. |
| **Raised** | Double drop shadow plus an inner top highlight. | `surface-raised` | Buttons, the bottom navigation, sheets and dialogs, chips and pills, tooltips, the segmented thumb. |
| **Raised primary** | Raised plus a soft sage halo. | `action-primary` | The primary button. |
| **Pressed** | Short drop shadow plus a small inset. | same as raised | `:active` state of raised controls. |

Theme tokens in `tokens.css` (same names in light and dark):

| Token | Recipe |
| --- | --- |
| `--shadow-carved` | `inset 2px 3px 6px <shade>, inset -2px -3px 5px <rim>` |
| `--shadow-carved-sm` | `inset 1px 2px 3px <shade>, inset -1px -1px 2px <rim>` |
| `--shadow-raised` | `0 8px 16px <drop>, 0 2px 3px <drop>, inset 0 1px 0 <rim>` |
| `--shadow-raised-sm` | `0 6px 12px <drop>, 0 2px 3px <drop>, inset 0 1px 0 <rim>` |
| `--shadow-halo` | `0 8px 18px <drop>, 0 0 14px color-mix(in srgb, var(--action-primary) 45%, transparent), inset 0 1px 0 rgb(255 255 255 / 0.25)` |
| `--shadow-pressed` | `0 1px 2px <drop>, inset 0 1px 3px <shade>` |
| `--scrim` | Backdrop of dialogs and sheets. |

| Tone | Light (wood) | Dark (charcoal) |
| --- | --- | --- |
| `<shade>` | `rgba(54, 35, 15, 0.42)` | `rgba(0, 0, 0, 0.62)` |
| `<rim>` | `rgba(236, 214, 176, 0.55)` | `rgba(255, 248, 230, 0.07)` |
| `<drop>` | `rgba(54, 35, 15, 0.38)` | `rgba(0, 0, 0, 0.60)` |
| `--scrim` | `rgba(36, 24, 9, 0.48)` | `rgba(0, 0, 0, 0.60)` |

`tokens.css` may name the three tones as helper variables; feature and component CSS use
only the `--shadow-*` recipes and `--scrim`.

Rules:

- Carved holds what you read; raised is what you press. A carved surface is never a
  button, and a raised surface is never a passive data container, except a raised
  emphasis `Card` (see *Components*).
- Do not nest carved in carved; inside a carved card use dividers (`border-subtle`) or
  carved-small tracks.
- A shadow is never the only boundary of a control: fields and outlined controls carry a
  1 px `border-strong` outline.
- Text never sits on `surface-sunken`.

### Motion

Motion tokens live in `scale.css`:

| Token | Value | Use |
| --- | --- | --- |
| `--duration-fast` | 120 ms | Tooltip fade, hover color. |
| `--duration-base` | 150 ms | Press and hover lift of raised controls. |
| `--duration-medium` | 200 ms | Dialog and sheet entry. |
| `--duration-grow` | 600 ms | Bars growing on chart entry. |
| `--duration-draw` | 900 ms | Line stroke drawing on chart entry. |
| `--duration-pulse` | 1400 ms | Skeleton pulse cycle. |
| `--ease-out` | `ease-out` | Entries and growth. |
| `--ease-in-out` | `ease-in-out` | Pulse. |

- Every transition and animation applies only under `prefers-reduced-motion:
  no-preference`. With reduced motion, state changes are instant, raised controls do
  not move, charts render complete and skeletons do not pulse.
- Raised controls lift 1 px on hover and drop 1 px with `--shadow-pressed` on press.
- No count-up numbers, parallax, looping decoration or celebration animation; a running
  state is shown with a static dot and its text, never a pulse.

### Layers, sizes and icons

Scale tokens in `scale.css`:

| Token | Value | Use |
| --- | --- | --- |
| `--control-height` | 44 px | Minimum height of every button, field, segmented option and icon button. |
| `--control-height-lg` | 48 px | Full-width actions in forms and sheets, the chat composer. |
| `--icon-sm` | 16 px | Icons inside chips, callouts and fields. |
| `--icon-md` | 20 px | Navigation, buttons and icon buttons. |
| `--icon-lg` | 24 px | Empty states. |
| `--z-sticky` | 10 | `ActionBar` and sticky summaries. |
| `--z-nav` | 20 | Top bar and floating bottom navigation. |
| `--z-tooltip` | 40 | Tooltip and chart tooltip. |

Dialogs and sheets open with `showModal()` and live in the browser's top layer, so they
need no z-index. Feature CSS uses no literal z-index.

## Components

### Component layer (`app/ui/`)

Every shared component lives in `fitos-web` `app/ui/`, styled by its own `app/ui/ui.css`
with `ui-*` classes built on the tokens. Screens compose these components and add layout
only.

**Consistency rule.**

- Screens only mount `app/ui/` components for buttons, fields, dialogs, cards, chips and
  the other components below.
- If a variant is missing, it is added to `app/ui/` (component, `ui.css` and the catalog),
  never styled in the screen.
- A test fails on a direct `<button>`, `<input>`, `<select>`, `<textarea>` or `<dialog>`
  outside `app/ui/`, and on button, field or dialog styles outside `ui.css`. Its list of
  exceptions names, per entry, the task that removes it, and must reach zero.
- Deviations kept by pinned tests: the friend and request rows of Comunidad stay
  community-built list items from shared parts (`Avatar`, `IconButton`, `Button`), not
  `ListRow`; and Ajustes > Datos y privacidad keeps four raw unavailable rows
  (`aria-disabled`) inside one carved `Card`.
- **Catalog page `/app/design`:** signed-in, not in the navigation, `noindex`, no member
  data. It shows every component and variant in light and dark side by side.

### Application shell

- **Sidebar:** logo lockup at the top, then the four primary destinations at 14 px with
  20 px icons. The active destination is carved; inactive is `text-secondary` with a
  `surface-muted` hover.
- **Rail:** compact mark, four icons, carved active item, `Tooltip` labels.
- **Top bar:** the four NAV-R01 controls as links with the `IconFace` (the `IconButton` face
  inside a link owned by the screen); the bell carries a single
  unread count in a `Badge` (`attention` fill, `on-action` text); an import needing review
  is a dot on the bell, never a separate text badge; the profile control is the `Avatar`.
- **Bottom navigation:** floating and raised; icon plus label; carved active tab with
  `aria-current="page"`.

### Buttons — `Button`, `ButtonLink`, `IconButton`

- **Primary:** `action-primary` fill, `on-action` label, `--shadow-halo`. One per card or section.
- **Secondary:** `surface-raised` fill, `text-primary` label, `--shadow-raised-sm`.
- **Tertiary:** no fill or shadow, `action-text` label; for low-emphasis actions next to others.
- **Danger:** `danger` label, no fill; followed by a `ConfirmDialog` unless the action is
  reversible by spec or a spec keeps another confirmation: the inline delete confirmation
  of Día, Mis alimentos and the recipe detail (REC-012, NUT-017), deleting a meal label
  (NUT-009, no confirmation) and «Quitar meta» in the weight goal sheet (no
  `ConfirmDialog`, as in mockup 04 v2). Never a bare icon-only destructive action.
- **States:** `busy` keeps the width, shows a `Spinner` and sets `aria-busy`; `disabled`
  drops the shadow and lowers contrast without going below 3:1 for its boundary.
- Height `--control-height` (44 px) at every width; `--control-height-lg` (48 px) for
  full-width actions. Label 14/20 Figtree 600; radius `lg`.
- `ButtonLink` has the same variants for navigation and renders a link.
- **IconButton:** 44 px circle, raised-small, `--icon-md` icon, required accessible name;
  quiet variant without fill for list rows.
- **`IconFace`:** the raised 44 px face of an icon control whose element belongs to the
  caller (a top-bar link); decorative, it lifts on hover, presses on `:active` and is
  carved while its page is current. The link carries the accessible name.
- Every interactive element has a visible focus ring: 2 px `focus-ring` at 3 px offset.

### Cards — `Card`, `ListRow`, `Stat`

- **`Card`** variants: **carved** (default for content: data cards, wells, lists),
  **raised** (an emphasis card that holds a decision, such as the assistant's proposal),
  **flat** (grouping on the canvas without depth). Radius `xl`, padding 16 px mobile and
  20–24 px desktop. At most one primary action per card; nest at most two levels.
- **`ListRow`:** a row inside a carved list, 44–52 px minimum, divided by `border-subtle`;
  variants with an action (`IconButton` or `Button`) and with a chevron (the whole row is
  a link). A selected row is raised.
- **`Stat`:** label, value in Fraunces with tabular figures, unit in Figtree, optional
  change in a raised pill and optional goal. Sizes: hero (56/48 px) and compact (17–20 px,
  for list values, tooltips and assistant facts). Provenance caption when the value is
  imported or estimated.

### Meters — `Meter`, `Ring`

- **`Meter`:** carved-small track on `surface-sunken`, `action-primary` fill, radius
  `full`; label and value in text beside it (the bar is never the only channel). Over a
  limit (kcal, macros), the fill turns `attention` and the text says so. A meter against a
  goal to reach (weekly sessions, the weight goal) is reached at or past its maximum and
  fills in `action-primary`, never `attention`.
- **`Ring`:** the same in a circle, with the figure in Fraunces at its center (weekly
  session target, kcal of the day).
- Both expose `role="meter"` or a text equivalent with the value, minimum and maximum.

### Inputs and forms — `Field`, `Select`, `Textarea`, `NumberField`

- One `Field` wrapper gives label above, control, hint below and error below.
- The control is carved (`surface-card`, `--shadow-carved-sm`) with a 1 px
  `border-strong` outline, radius `lg`, height `--control-height`.
- **Read-only:** `surface-muted` fill, no carved shadow, `text-primary` text (for example the
  Idioma field of Ajustes).
- Focus: the 2 px `focus-ring` outline; error: `danger` outline, an icon and the message
  linked with `aria-describedby`.
- `Select` has its own arrow on a native `<select>`. `Textarea` can grow with its content.
- `NumberField` is built on `DecimalInput`: Spanish decimal comma, the right
  `inputmode`, tabular numerals and a unit inside the field.
- Placeholders never replace labels. Validation appears inline and on submit; never move
  focus without announcing the error.

### Dialogs and sheets — `Dialog`, `ConfirmDialog`, `Sheet`

- One `Dialog` on the native `<dialog>` with `showModal()` and `aria-modal="true"`, with
  an `open` fallback for jsdom. No manual focus trap.
- Bottom sheet on mobile (raised, top corners `2xl`, grab handle), centered dialog on
  desktop (raised, radius `xl`). Backdrop `--scrim`.
- Escape and a backdrop click close it; focus returns to the control that opened it.
- Title in Fraunces (H2 size); actions at the end, primary last on desktop and first
  in a full-width stack on mobile.
- **`ConfirmDialog`:** title, consequence in one sentence, the confirming action
  (`danger` when destructive) and Cancelar. Replaces every `window.confirm`.
- **`Sheet`:** forms and pickers (measurement, weight goal, targets).

### Navigation and segmented controls — `Segmented`, `Tabs`

- **`Segmented`:** carved track with a raised thumb on the selected option; options
  44 px high. **One segmented control per screen.** It switches views inside a tab. A
  date, range or filter is a compact button or a sheet, never a second row of pills. Two
  exceptions: the exercise library keeps two labelled groups of selectable `Chip`s, Origen
  (Todos / Mis ejercicios / Archivados) and Tipo (Todos / Fuerza / Cardio), and Nutrición >
  Día shows the selected day's date strip and macro summary under the segments.
- **`Tabs`:** the same look with real tab semantics: `role="tablist"`, `role="tab"` with
  `aria-selected` and `aria-controls`, `role="tabpanel"`, and arrow keys, Home and End.
- Primary destinations live in the shell only. Never duplicate them as a segment.
- Breadcrumbs only on deep detail pages. Icon-only controls need an accessible name.

### Badges, chips, and status — `Badge`, `Chip`

- **`Chip`:** raised pill (`--shadow-raised-sm`, radius `full`, caption text), for
  selectable filters, sources and the change pill of a `Stat`.
- **`Badge`:** flat pill with a soft fill for status:
  - Positive or active: `action-pill` with `text-primary`.
  - Estimate or review: `attention-soft` with `attention-text`.
  - Caution: `caution-soft` with `caution` text.
  - Neutral: `surface-muted` with `text-secondary`.
  - Error: `danger` text with an icon.
  - Count (bell): `attention` fill with `on-action` text.
- Always include text; a dot alone is not a status.

### Feedback — `Callout`, `Spinner`, `Tooltip`

- **`Callout`:** carved block with an icon, a bold first line and an optional action;
  variants info, caution, error (`role="alert"` only for errors that need attention now)
  and estimate. An optional heading `title` (level 2 or 3) serves alerts that hold a
  heading. Retry offers a secondary «Reintentar» inside a card or other content, and a
  primary one on a full-screen error page (`app/app/error.tsx`). Other retry labels
  («Volver a cargar», «Volver a intentar», «Actualizar resumen») stay where existing copy
  and pinned tests fix them. Saved notices are info `Callout`s in the existing status
  region; there is no toast, and an error is never shown only transiently.
- **`Spinner`:** only inside a busy `Button` or a small inline wait; never for page-level loading.
- **`Tooltip`:** raised, radius `md`, on hover and focus, never the only place of
  essential information.

### Page structure — `PageHeader`, `ActionBar`, `Avatar`, `MacroLine`, `Timer`

- **`PageHeader`:** the page `h1`, an optional subtitle, the segmented control and page
  actions. It is the only place a page title is rendered. With only a title it renders the
  bare `h1`.
- **`ActionBar`:** sticky raised bar for the primary action of long forms and the
  session logger, with safe-area padding, at `--z-sticky`.
- **`Avatar`:** 40 px in the top bar and lists, 64 px on profiles; generated initials in
  Figtree 600 on a deterministic token color (first letters of the first and last words
  unless the caller passes the initials, as Comunidad does with the contract's rule). No
  photo; never carries status.
- **`MacroLine`:** «Proteína 96 g · Carbohidratos 148 g · Grasas 34 g», plus «Fibra» when
  known, with values in tabular figures; one component for every place macros are listed,
  except where pinned Nutrición tests fix the short «P x g · C x g · G x g» line.
- **`Timer`:** carved container, time in Fraunces with tabular figures, `role="timer"`
  and a visible running or paused state in text; a running timer shows a static sage dot
  before «En marcha», with no pulse.
- **`Checkbox`:** the label first, then a carved 24 px box inside a 44 px target; used for a
  completed set.
- **`Figure`:** a term and its value inside the caller's description list (cardio summary,
  exercise figures, history stats).

### Charts — `LineChart`, `BarChart`, `Sparkline`, `DataTable`

- **Number first.** A chart view leads with a `Stat`: the current value large in Fraunces
  with its unit, the change in a raised pill, and the goal when it exists. The chart sits
  below it in a carved well.
- **Own SVG**, no chart library. `LineChart` and `BarChart` (`app/ui/Charts.tsx`) own the viewBox, the scales with round
  ticks, the grid (`border-subtle`), the axes (`text-tertiary`, caption size) and the
  centering of the plot at every width.
- `LineChart`: smoothed trend in series 1 with a light area and its direct label, raw
  points dimmed, the last point highlighted; a progression or waist line joins its real
  values with straight segments instead. `BarChart`: the current week highlighted, the
  others lighter. `Sparkline`: trend only and decorative (`aria-hidden`, no tooltip, keys
  or «Ver datos»), for Hoy and compact rows, because its whole card is a link.
- **Weight goal:** a dashed `attention` line labelled «Meta N kg» in `attention-text`.
  The goal is also named in the `Stat` and the text summary («X kg restantes», «Meta
  alcanzada» in neutral tone); the figures come from the server (`contracts/progress-api.md`).
- **Interaction:** in `LineChart` and `BarChart` the value and date appear in a raised
  tooltip (internal to the chart) on hover or touch; the chart is focusable, arrow keys
  move the point and Escape hides it. The `Sparkline` has none of this.
- **Entry motion:** the stroke draws and bars grow on entry, only without reduced motion.
- Every chart has a text summary and a **«Ver datos»** disclosure with one shared
  `DataTable`; missing data is «sin registro», never zero.
- At most four series, direct labels, color never the only channel, no pattern fills.
- No range selector (range stays in propose 08c), no projections and no prediction or
  expected-progress bands.
- Dark charts use the same roles; the theme swaps their values.

### Tables and lists

- `DataTable`: header row in `surface-muted` with caption-size labels, left aligned;
  rows 44–52 px with `border-subtle` dividers and tabular numerals.
- Source/provenance column or caption for imported data.
- On mobile, rows become stacked label/value blocks; never horizontal-scroll primary data.
- Sort and filter controls are visible text controls, not hidden behind an unlabeled icon.

### Import review

- Two-column desktop layout: source/preview on the left, extracted or mapped fields on the right.
- Mobile: stacked with a sticky confirm bar.
- Each field shows value, unit, and confidence (`Alta`, `Media`, `Baja`, `Revisar`).
- Estimates use `attention-soft` plus explanatory text, never color alone.
- Duplicates and unmapped items are grouped, not hidden in a long list.
- Primary: `Confirmar y guardar`; secondary: `Descartar`. Destructive batch actions require a typed or explicit confirmation.

### Assistant

- Clear scope statement: answers use the member's data only.
- No suggested prompts or streaming: the chat shows the member's question and the
  complete answer.
- Answers cite the data range used and link to the underlying record.
- Proposed writes appear as a supervised action card with **Revisar** and **Descartar**;
  Revisar opens the owning screen prefilled, and the save there is the acceptance. No
  silent writes. Descartar asks through a `ConfirmDialog`.
- Denied or out-of-scope requests explain the limit without leaking data.
- The assistant's answers are carved wells with the compact mark as avatar; the member's
  messages are the only solid color (`action-primary` with `on-action`).
- The proposal card is a raised `Card` with a «Propuesta» eyebrow, a Fraunces title, a
  carved list of entries and the two buttons (Revisar primary, Descartar secondary).
- Server-calculated facts are compact `Stat`s in a carved block, each value carrying its
  unit as one text («8 sesiones», «1.234,5 kcal»); sources are `Chip`s.
- «Nueva conversación» is one round `IconButton` in the head row at every width; below
  768 px the conversation list is its own view. Each delete button is named «Eliminar»
  with the conversation title as its accessible description. There are no day separators
  (messages carry no date). While a reply is pending the question stays in the composer
  and enters the log with its answer.
- The composer is fixed at the bottom: a carved `Textarea` that grows, a counter and a
  round send `IconButton` named «Enviar». Enter sends, Shift+Enter adds a line, IME
  composition is respected, and an empty or busy composer does not send.
- The conversation opens at the last message and scrolls when a new one arrives; while
  busy, a dot indicator keeps «Estoy preparando una respuesta…» for screen readers.

### Privacy and professional access

- Encryption/status cards may use the sage tint, but only for verified states.
- Access list rows show professional name, specialty, scopes, granted date, and a revoke action.
- Revocation is a visible primary-risk action with a confirmation dialog that explains the immediate effect.
- Do not use fear-based copy. Explain what is shared, what is not, and how to stop it.
- Security claims must be literal and verifiable; see "Reference Content Is Not Product Scope".

### Social surfaces

- **Streak badge:** compact pill on the Hoy Entreno card, for example "4 semanas". Numeric,
  no flame icon, no countdown, no loss-pressure copy.
- **Visibility chip:** text chip using the status palette: "Privado" (neutral),
  "Amigos" (sage tint), "Público" (terracotta tint). Text always accompanies color.
- **Avatar:** the `Avatar` component: generated initials in Figtree on a deterministic
  token color. There is no photo upload in the MVP, and the avatar never carries status.
- **Friend row:** avatar, display name or handle, streak, weekly consistency, and an
  overflow action for remove, block, or report. No ranking position and no
  "ahead/behind" framing.
- **Public profile:** editorial header with avatar, name, handle, optional bio, and
  only the allowlisted metrics. A private profile shows a minimal neutral page.
- **Privacy controls:** one decision per row with plain-language explanation; the
  member can preview the public view before enabling it.
- Social screens use the same canvas, components, and type scale as the rest of the app.
  Do not introduce a separate playful or gamified visual language.

### Empty, loading, and error states — `EmptyState`, `Skeleton`

- **`EmptyState`:** the compact mark or a `--icon-lg` icon, a Fraunces title, one
  sentence on what will appear and one primary action.
- **`Skeleton`:** carved-small blocks on `surface-sunken` that match the final layout,
  with a pulse that is off under reduced motion, plus a visually hidden
  `role="status"` «Cargando…». No spinner for page-level content.
- Errors state what happened, what to do, and whether data was saved; they use a
  `Callout` with «Reintentar» (secondary inside a card; see *Feedback*). Destructive
  failures keep the member's input.
- **App pages** (Spanish copy, no traces or internal codes):
  - `not-found`: lockup, a large «404» in Fraunces `text-tertiary`, a title and a way
    back (to Hoy inside `/app`, to the start outside it).
  - `error`: the shell stays mounted; the content shows a `Callout` with a primary
    «Reintentar» (calls `reset()`) and «Ir a Hoy».
  - `global-error`: replaces the whole layout, so it carries its own compact mark and
    one «Recargar» button.
  - `loading`: the `Skeleton` inside the mounted shell.
  - Under `/app`, an unknown route falls through to `app/not-found.tsx`, which renders the
    shell for `/app` paths: `notFound()` from a page there would answer HTTP 200, because
    the layout streams.
- **Caddy 502/503:** a static page served by `handle_errors` with inline styles, system
  fonts (a system serif for the title, `system-ui` for text) and no app or web fonts. It
  uses the palette hex values inline and follows the system color scheme, since it has no
  access to the theme cookie. `/` must keep answering 200 for the frontend healthcheck.

## Screen Patterns

These are structural, not wireframes. Layout may evolve; hierarchy, tokens, and provenance rules may not.

### 1. Today dashboard

- Read-only daily briefing: no logging, starting, editing, or uploading. The only
  interactions are navigation shortcuts (the card links, the «Ver sesión» rows, Añadir
  comida, Fijar un objetivo and the empty-state shortcut), the streak badge and the retry
  of a card that failed to load, and a quiet layout customization control.
- Page title (through `PageHeader`): the single `h1` is «Hoy», with the date above it and
  the greeting as its subtitle; the streak badge sits on the Entreno card.
- Three domain cards, each a carved card that navigates; none is an action:
  - **Entreno:** the weekly session target as a `Ring` and the streak badge.
  - **Nutrición:** the day's kcal as a `Ring` and the macros as `Meter`s.
  - **Progreso:** the current weight as a `Stat`, a `Sparkline`, and the goal with
    «Faltan N kg» with a `Meter`, or «Meta alcanzada», when a weight goal exists.
- The cards have the same content at every width: three stacked cards on mobile, one row
  of three on desktop.
- Below the cards, today's sessions. There is no next-session card, no per-day week
  dots and no celebration. Later modules (weekly pulse, highlights, professional, data
  status, social) follow `docs/hoy-dashboard.md` when a propose builds them.
- Social and professional cards appear only when sharing or a relationship is active.
- The first screen must include at least one item the member does not already know,
  such as a highlight, a pending proposal, or the distance to a target. The layout is
  customizable, but the header and the three domain cards stay fixed.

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

- Two segments: Cuerpo and Entreno. This is the screen's only segmented control.
- No range control: Cuerpo covers the last 90 days and Entreno the current week and the
  last 12 weeks.
- Weight: number first (latest value, change over the range and the goal when it
  exists), then raw points plus smoothed trend and the dashed goal line. Waist is a
  separate chart in cm, never a dual axis with kg.
- Training: weekly strength volume first, session frequency and exercise progression
  next; cardio in its own block, never mixed into the volume.
- Every chart has a text summary and a table alternative. Missing data is "sin
  registro", never zero.
- The only writes are add/edit/delete body measurement and set, change or remove the
  weight goal (a sheet in Cuerpo, offered once there is at least one measurement; see
  `contracts/progress-api.md`).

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

- Conversation with scope statement; no suggested questions.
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
- Friend requests as one-decision rows: accept and decline (no block action there).
- The community avatar shows the contract's initials (first letters of the first two words
  of the display name, else the first letter of the handle); the top bar computes first
  and last word.
- Public profile preview uses the same layout as `/u/{handle}`.
- Visibility chips state the current setting at a glance.
- Block and report are reachable from the friend row and from a public profile.
- No feed, leaderboard, challenge, or messaging surface.

## Responsive Baseline

| Viewport | Behavior |
| --- | --- |
| 390×844 | Single column; top bar with the compact mark + floating bottom navigation; cards full width; tables become stacked rows; 44 px touch targets; sticky primary actions; simplified charts with the number and text summary; dialogs as bottom sheets. |
| 768×1024 | Icon rail with the compact mark; 8-column grid; 2×2 Stat cards; two-column panels only when each column stays ≥ 320 px. |
| 1280×800+ | 256 px sidebar with the lockup; 64 px top bar; 12-column grid; 1240 px content cap; 7/5 or 8/4 panel splits; centered dialogs. |
| 1440+ | Keep the 1240 px content cap; do not stretch forms or reading text. |

Additional rules:

- Test at 200% zoom; no horizontal scrolling for primary content.
- Long Spanish labels wrap rather than truncate, unless a tooltip or accessible alternative exists.
- Bottom sheets become centered dialogs on desktop; focus stays in the open dialog and returns on close.
- Do not hide critical actions behind hover-only interactions.

## Theme and Dark Mode

- Two values, `light` and `dark`; light is the default. There is no automatic or
  system mode: the operating-system preference never switches the app theme.
- The last choice is kept in a cookie. An inline script in the root layout reads it
  before hydration and sets `data-theme` (`light` or `dark`) on `<html>`, so the first paint already has the right theme (no flash). Without a cookie,
  the theme is light.
- Public screens (login, registro and the other screens outside the shell) respect the
  cookie. When a signed-in member's profile loads, the saved profile theme is applied and
  written to the cookie; changing the theme in Ajustes updates both.
- No backend or contract change: `Profile.theme` stays `light|dark`.
- `tokens.css` keeps light values in `:root`, the cookie's dark theme in
  `:root[data-theme="dark"]:not(.light)` and the saved member theme in the `.dark` and
  `.light` classes, which `ProfileProvider` toggles when a profile loads; all blocks hold
  identical names. Clearing the profile removes both classes, so the page returns to the
  cookie theme. The page's colors never follow the system preference (without JavaScript it stays light); only the
  `theme-color` metas are per scheme.
- `theme-color` and `color-scheme` follow the active theme (see *Identity and Metadata*).
- Dark uses the same component geometry, spacing and depth recipes; only token values
  change. Raised surfaces are lighter (`surface-raised`) and carved ones darker
  (`surface-card`) than the canvas, with stronger shades and a faint rim.
- Never auto-invert images, charts, or the logo. Use the dark logo files and token-aware charts.
- Test every screen in both themes before considering a feature complete; the
  `/app/design` catalog shows both side by side.

## Accessibility Baseline

- Target WCAG 2.1 AA.
- Text contrast ≥ 4.5:1; large text, UI boundaries and chart marks ≥ 3:1.
- No text on `surface-sunken`; `action-primary` and `attention` are never text; colored
  text uses `action-text`, `attention-text` or `danger`.
- Field and control boundaries use `border-strong`; a shadow is not a boundary.
- Visible focus ring on every interactive element.
- Full keyboard access to primary flows; modal dialogs keep focus inside and restore it on close.
- Tabs and segmented controls work with arrow keys; tabs expose `aria-controls`.
- Form fields have persistent labels, helper text, and associated errors.
- Status is communicated with text/icon, not color alone.
- Charts have a text summary and accessible table alternative; the chart tooltip is
  reachable with the keyboard.
- Touch targets ≥ 44×44 px at every width.
- Respect `prefers-reduced-motion`: no transition or animation runs under `reduce`.
- Loading states announce «Cargando…» through a visually hidden status.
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

- Use wood surfaces in light and warm charcoal in dark, sage for actions and terracotta for attention.
- Carve content (data cards, wells, lists, chart wells, fields) and raise actions (buttons, navigation, sheets, chips, tooltips).
- Use Fraunces for page titles, section titles and figures, with tabular figures.
- Use Figtree for text, labels and controls.
- Lead data views with the number; put the chart in a carved well below it.
- Build every screen from `app/ui/` components; add a missing variant to `app/ui/` and the catalog.
- Use `border-strong` to outline fields and controls.
- Use `action-text` and `attention-text` for colored text.
- Keep the 256/64 shell and 1240 px content cap on desktop.
- Show provenance and confidence next to imported or AI-generated data.
- Keep one primary action per card or section.
- Design mobile first, then expand; check light and dark.
- Reuse tokens; add a role or token before adding a one-off value.

### Don't

- Don't use white surfaces or white cards, pure black, neon mint, glassmorphism, or decorative gradients.
- Don't put text on `surface-sunken`, or use `action-primary` or `attention` as text color.
- Don't use raw hex, `rgb()`, `rgba()`, literal shadows, radii, font sizes or z-index in feature CSS.
- Don't write a direct `<button>`, `<input>`, `<select>`, `<textarea>` or `<dialog>`, or style buttons, fields or dialogs, outside `app/ui/`.
- Don't make carved surfaces look pressable or raised surfaces hold passive data.
- Don't animate without checking `prefers-reduced-motion`.
- Don't add Recharts or another chart library, range selectors, projections or prediction bands.
- Don't use Stitch output or any generator as a source of truth for the design.
- Don't copy the clinical persona, telemetry, or security claims from reference screens.
- Don't use terracotta for errors or color-only status.
- Don't introduce a second visual system or component layer, including for the professional surface.
- Don't shrink dark-mode radii or spacing.
- Don't duplicate the page title in the top bar.
- Don't hide revocation, export, or deletion in deep settings.
- Don't present estimates as exact measurements.

## Design Decisions

1. Name and identity: resolved in v3.0. FitOS keeps its name. The logo is a growth ring
   with a Fraunces F inside, a sage arc (progress) and a terracotta dot (where you are).
   The full lockup («Fit» in ink, «OS» in sage) is for the desktop sidebar and root error
   pages; the compact mark is for mobile, the shell and the auth screens, with a heavier stroke and no dot at 32 px or less. The favicon
   is a light Fraunces F on a rounded sage square. See *Identity and Metadata*.
2. Icons: resolved. lucide-react at a fixed 1.5 px stroke, sized with the `--icon-*` tokens.
3. Charts: resolved in v3.0. Own SVG components in `app/ui/` (`LineChart`,
   `BarChart`, `Sparkline`, `DataTable`), no Recharts or other chart
   library. Number first, at most four series with direct labels, semantic token colors,
   a «Ver datos» table, no pattern fills, no range selector and no projections.
4. Professional density: resolved. Compact table with a detail panel on desktop and
   stacked rows on mobile.
5. Imagery: resolved. No stock photography; typographic empty states with the logo mark
   or a single icon, no illustration and no wash.
6. Depth: resolved in v3.0. Content is carved and actions are raised; the page background
   is flat. Depth is soft. The sage wash is retired.
7. Theme selection is explicit, with light as the default and no automatic mode. The
   choice is kept in a cookie read before hydration; Ajustes changes it and the saved
   profile theme updates it.
8. High-contrast theme: resolved. Not in the MVP; light and dark only.
9. Streak badge: resolved. Weeks only, no progress ring. Current-week progress appears in
   the detail sheet.
10. Avatar policy: resolved. Generated initials only; photo upload with moderation is
    deferred.

## Changelog

- **v3.0 (2026-12-13) — Nature.** Propose `nature-overhaul`, release v0.10.0. Renames the
  direction from Mineral Wellness to Nature and replaces the Stitch set as source of
  truth with this document, the tokens and `app/ui/`. Palette: light in wood tones
  without whites and dark in warm charcoal, sage `action-*` and terracotta `attention-*`,
  the same 24 roles re-measured (84 WCAG pairs, 0 failures), no text on `surface-sunken`,
  `border-strong` as the control outline. Type: Fraunces for headings and figures and
  Figtree for text and controls, through `next/font/google`, replacing Newsreader and
  Geist. Depth: carved content and raised actions with `--shadow-*` and `--scrim` tokens
  per theme, plus motion, type scale, control heights, z-index, icon and radius tokens in
  `scale.css`, with reduced-motion respected. Identity: growth-ring logo, lockup, compact
  mark, sage favicon, theme colors and no manifest. Theme: light by default, explicit
  choice kept in a cookie read before hydration, no system mode. Components: one shared
  layer in `app/ui/` with `ui.css`, a consistency test with an exceptions list that goes
  to zero, and the `/app/design` catalog. Charts: number first, own SVG with tooltip,
  keyboard and entry motion, the weight goal line, no range selector. Shell: floating
  bottom navigation, logo in the shell, no duplicated title, Cerrar sesión only in
  Ajustes. Adds app error and loading pages and the Caddy 502/503 page. Rewrites Design
  Decisions 1, 3, 5, 6 and 7.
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
