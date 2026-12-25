# Changelog

Sistema de versionado: semver (`MAJOR.MINOR.PATCH`).

- **MAJOR** — cambios que rompen la compatibilidad (cambio de nombre de tokens, eliminación de componentes canónicos, reestructura del sistema).
- **MINOR** — nuevos tokens, nuevos componentes canónicos, nuevos patrones. Compatible con versiones previas.
- **PATCH** — fixes de docs, refinamiento de tokens existentes sin cambio de nombre, clarificaciones.

---

## [0.2.1] — 2026-12-25

### Cambiado
- **La skill `/rediseño`** (Linear 5IN-1142) construye la opción recomendada y la deja en la lista final, en vez de
  esperar confirmación. Pregunta antes solo si cambia una pieza del kit, si hace falta una dependencia npm, si falta un
  archivo del design system o si lo pedido contradice `anti-patterns.md`. `DESIGN.md` §10 dice lo mismo. Sus rutas llevan `.design-system/`, como se ven
  desde kronos-web. Ya no deriva a `frontend-design`, que se archivó.
- **zeus-v2:** su `kronos-mining-design` pasa a ser un puntero a `DESIGN.md`, con logos y fuentes.

---

## [0.2.0] — 2026-11-20

El estándar de noviembre de kronos-web pasa al design system (Linear 5IN-824, padre 5IN-823). Desde esta
versión el design system y `src/styles/ESTANDAR.md` piden lo mismo, y `tests/design-system-al-dia.test.mjs`
de kronos-web lo vigila.

### Cambiado
- **Titulares tipo oración, livianos (peso 300) y sin naranjo dentro.** Reemplaza la regla de titulares en
  mayúsculas con palabra naranja: medidas el 13-nov-2026, ninguna de las referencias (Anduril, Saronic, Mach,
  Hadrian) usa titulares de sección en mayúsculas. `typography.md`, `anti-patterns.md`, `tokens.md` y
  `DESIGN.md`.
- **Movimiento:** 7 patrones con nombre y fichas de duración (150/250/400/700 ms) y curva (taller, entrada,
  salida), tomadas de Material 3 y Carbon. `design/animations.md` se reescribe.
- **Grises:** 4 de texto (1 / 0,78 / 0,62 / 0,55, ninguno bajo 0,55) y 2 de línea (0,14 / 0,4).
- **Esquinas rectas en todo**, también en las tarjetas.
- **La referencia Astro** (`reference/astro/CTASection.astro`) pasa a ser el cierre del estándar.
- **La skill `/rediseño`** trabaja con el kit del estándar.

### Retirado (queda escrito en las secciones "Retirados" de cada documento)
- Fondo WebGL animado (shader mesh gradient), revelado de titulares con GSAP SplitText, brillo pulsante y
  destello en botones, contadores animados, tarjetas con giro 3D y aparición tarjeta por tarjeta.
- Componentes marcados DEPRECADO: TechnicalCatalog, LogoCarousel, Button.

### Para las apps (zeus-v2, km-cotizador)
- No se cambió ningún token de color ni se borró ninguno. Las fichas `--k-*` son nuevas y viven en
  kronos-web. zeus-v2 mantiene su propia copia de reglas en `.agents/skills/kronos-mining-design/`, que no
  cambia sola: si una app vuelve a tocar su UI, debería tomar la regla de titulares tipo oración.

---

## [Unreleased]

### Pendientes de baja prioridad (deuda técnica conocida)

Ninguno bloquea el uso del sistema en producción. Atacar cuando haya fricción real.

**Tokens y fixes cosméticos (ex-Ola 3 del proyecto origen):**
- Tokenizar los rgba blancos convencionales (`rgba(255,255,255,X)`) como tokens semánticos (`--text-on-dark-*`, `--border-on-dark-*`). Hoy viven como convención en `design/tokens.md §1.4` pero siguen hardcodeados en componentes.
- Reemplazar adjetivos subjetivos en `DESIGN.md §1` ("restraint extremo", "jerarquía brutal", "espacio negativo generoso") por los valores numéricos equivalentes que ya existen más abajo en el mismo doc. Es una contradicción filosófica del documento consigo mismo.
- Añadir alias explícito `--font-mono → --font-heading` en `tokens/typography.css` **ya resuelto en v0.1.0**.

**Componentes pendientes:**
- Crear `reference/react/CTASection.tsx` (o mejor: `reference/react/DashboardSection.tsx`) para stack React. El canónico actual (Astro) es de marketing/hero; las apps Kronos necesitan un canónico orientado a dashboards de trabajo. Nace del proyecto `lector-planos`.
- Crear canónico de card (`reference/astro/Card.astro` o equivalente) para componentes de contenido editorial. El sistema hoy solo tiene la sección hero.
- Migrar los componentes legacy de `kronos-web` al kit del estándar: en curso en Linear (5IN-825 a 5IN-830).

**Referencias visuales:**
- Archivar screenshots de Anduril, Saronic y Mach en `design/references/*.png` antes de que rediseñen y pierdas el benchmark. Formato: `[empresa]-home-[YYYY-MM].png`.

**Integraciones futuras:**
- Evaluar añadir `tokens/colors.json` en formato DTCG (W3C 2025.10) si se integra con Style Dictionary o Figma MCP.
- Pre-commit hook que ejecute `scripts/check-tokens.sh` automáticamente antes de cada commit del repo de diseño.
- CI check de los repos consumidores que verifique que el submodule está sincronizado con una versión mínima del design system.

---

## [0.1.1] — 2026-04-05

### Hardening y production readiness

- **Repo pasa de privado a público.** Simplifica el CI/CD de todos los consumidores (Netlify, Vercel, Railway) sin comprometer secretos — el design system no contiene info sensible, solo tokens, docs, fonts y componentes de referencia.
- **Nuevo smoke test `scripts/check-tokens.sh`.** Valida los 3 archivos `tokens/*.css` antes de commit: detecta comentarios con `/*/` (el bug que rompió Tailwind v4 en la Fase B de integración con `kronos-web`), balance de llaves, balance de paréntesis, balance de comentarios, convenciones de header. Ejecutar con `bash scripts/check-tokens.sh`.
- **CHANGELOG expandido** con sección de deuda técnica honesta para futuros contribuyentes.

### Fixes previos (post v0.1.0, pre v0.1.1)

- `fix(tokens)` commit `a79a9ef`: escape `*/` inside comment of `tokens/colors.css` that was breaking CSS parsers. El comentario contenía `reference/*/CTASection` que cerraba el bloque de comentario prematuramente.

---

## [0.1.0] — 2026-04-04

### Primera versión extraída desde `kronos-web/`

**Origen.** Este repo nació de la extracción del design system que previamente vivía
dentro del repo `kronos-web/`. El objetivo: convertirlo en fuente de verdad compartida
entre la web y las múltiples apps React de Kronos Mining.

### Incluido

**Tokens** (`tokens/`)
- `colors.css` — paleta completa: primary (azul corporativo), accent (naranjo firmado), neutrals, shadows
- `typography.css` — `@font-face` de Instrument Sans + Geist Mono con alias `--font-mono`
- `spacing.css` — 6 tokens semánticos: `--space-section-y/x`, `--space-actions-gap`, `--space-headline-to-sub`, `--space-sub-to-actions`, `--space-actions-to-footer`

**Documentación** (`DESIGN.md` + `design/`)
- `DESIGN.md` — router del sistema con los 10 principios
- `design/tokens.md` — uso semántico de cada token, regla del 5% del accent, opacidades rgba sobre dark
- `design/typography.md` — escalas, tracking, uppercase rules, pesos permitidos
- `design/components.md` — catálogo de 31 componentes del proyecto web origen (1 canónico, 8 utilitarios, 19 legacy, 3 pendientes)
- `design/animations.md` — los 4 patrones firmados: shader mesh gradient, GSAP SplitText, shimmer button, liquid fill outline
- `design/anti-patterns.md` — reglas inviolables (cromáticos, componentes, animación, layout, idioma, arquitectura, accesibilidad)
- `design/references.md` — 3 referencias canónicas (Anduril, Saronic, Mach) + 8 secundarias con ratings

**Fuentes** (`fonts/`)
- `InstrumentSans-Variable.ttf` (variable 100-900, stretch 75-100%)
- `GeistMono-Variable.ttf` (variable 100-900)

**Componentes canónicos** (`reference/`)
- `reference/astro/CTASection.astro` — componente de referencia stack Astro. Incluye shader WebGL (Paper Shaders), GSAP SplitText + ScrollTrigger, botones con shimmer sweep + glow pulse + liquid fill clip-path. Tokens consumidos desde `@theme` vía `var(--color-*)`. Reduced-motion defensivo. Mobile degradation.

**Skill Claude Code** (`skills/rediseño/`)
- `SKILL.md` — skill de 72 líneas (refactorizado desde 214) para rediseñar páginas/componentes replicando el canónico. Portable a cualquier repo consumidor copiándolo a `.claude/skills/rediseño/`.

### Decisiones arquitectónicas importantes de esta versión

1. **Repo independiente, no monorepo.** Cada producto Kronos mantiene su propio repo; el design system es un cuarto repo consumido vía git submodule.
2. **Git submodule** como mecanismo de distribución, no npm package. Razón: los archivos markdown (DESIGN.md, skill) deben ser leíbles por Claude Code como archivos locales, no enterrados en `node_modules/`.
3. **Tokens en CSS nativo + Tailwind v4 `@theme`.** Sin Style Dictionary, sin JSON DTCG (por ahora), sin herramientas de build. La simplicidad es intencional.
4. **Legacy token `--font-heading`** preservado con alias nuevo `--font-mono` para evitar romper clases Tailwind en repos consumidores.
5. **Una sola versión del canónico por stack.** `reference/astro/`, `reference/react/`, etc. El mismo vocabulario visual se implementa nativamente en cada framework en lugar de compartir código entre ellos.

### Previo a la extracción (histórico del proyecto `kronos-web/`)

Este sistema se construyó incrementalmente en `kronos-web/` durante marzo-abril 2026:

- **Rediseño del CTASection** con estética Anduril-style (shader + GSAP + shimmer).
- **Fase 1 del design system:** creación de `DESIGN.md`, `CLAUDE.md`, `tokens.md`, `anti-patterns.md`, comentarios semánticos en `@theme`.
- **Investigación de comunidad** sobre cómo estandarizar design systems para Claude Code (3 reportes en `investigacion/`).
- **Ola 1:** creación de `typography.md`, `components.md`, `animations.md`, `references.md` + `.gitkeep`.
- **Ola Bonus:** limpieza del canónico (cero hex hardcodeados, cleanup parametrizado, reduced-motion defensivo).
- **Ola 2:** refactor del skill `rediseño` de 214 a 72 líneas.
- **Extracción a repo propio** (esta versión).
