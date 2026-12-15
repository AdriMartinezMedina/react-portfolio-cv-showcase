# Roadmap del portfolio

Roadmap vivo: qué falta, en qué orden y con qué criterio de cierre.

> Última revisión: 2026-12-15 · Versión publicada: **1.0.22** · <https://adrianmartinezmedina.dev>

Estados: ✅ hecho · 🟡 parcial · ⬜ pendiente. Esfuerzo: **S** ≤ 1 día · **M** 2–4 días · **L** 1–2 semanas.

## Dónde estamos

- ✅ CV y portfolio bilingües, temas, CV imprimible, `.vcf`, «Cómo está hecha» con cifras de calidad medidas.
- ✅ 1.0.22: hosting en Vercel con el dominio propio y enlaces a los escaparates públicos de cada proyecto.

## Fase 0 — Homogeneización con el resto de proyectos (prioritaria)

Alinear el código con los [estándares comunes](./ESTANDARES.md). Auditoría del 2026-12-15: ~5.200 líneas, **5 % de
líneas comentadas**, 22 tests unitarios y **ningún e2e**.

| Id | Tarea | Esfuerzo | Estado |
| --- | --- | --- | --- |
| F0.1 | **e2e con Playwright**: navegación por anclas, cambio de idioma y tema, «Cómo está hecha», CV imprimible, descarga `.vcf`, enlaces de proyectos (demo y escaparate), móvil y escritorio | M | ⬜ |
| F0.2 | **e2e en CI** junto al workflow *Quality* | S | ⬜ |
| F0.3 | **Lógica en clases**: `ProfileRepository` (mezcla contenido y traducción de `src/data`), `GitHubActivity` (último cambio con caché), `VCardBuilder`; los componentes siguen siendo funciones | M | ⬜ |
| F0.4 | **Comentarios**: cabecera de propósito en cada componente y JSDoc en `utils.ts`, `hooks.ts`, `i18n.ts` | S | ⬜ |
| F0.5 | Documentación para IA y escaparate: `AGENTS.md`, `docs/ESTANDARES.md` común, `scripts/sync-showcase.mjs` | S | ✅ |

## Fase 1 — Contenido

| Id | Tarea | Esfuerzo | Estado |
| --- | --- | --- | --- |
| C1 | **Tramuntana Automotive** como proyecto (cuando tenga su v1 y su escaparate) | S | ⬜ |
| C2 | Decidir las ramas abiertas en GitHub: `feature/nuxt-calendar-1-0` (1 commit sin fusionar), casos de estudio de Soft Line y Travel Compositor (ya fusionados: borrar ramas), `release/1.0.18` (borrar) | S | ⬜ |
| C3 | Fecha de «último cambio» de cada proyecto: hoy se lee del escaparate; mostrar la versión publicada (p. ej. desde el README del escaparate o un `version.json`) | S | ⬜ |
| C4 | Capturas de los proyectos al día con sus rediseños (script de capturas común) | S | ⬜ |

## Fase 2 — Mejoras

| Id | Tarea | Esfuerzo | Estado |
| --- | --- | --- | --- |
| M1 | Página por proyecto (`/proyectos/<id>`) con el caso de estudio: problema, decisiones, arquitectura y métricas | L | ⬜ |
| M2 | Analítica sin cookies (Vercel Web Analytics en el plan incluido, sin *Plus*) | S | ⬜ |
| M3 | Prerender de la página para SEO (los textos ya son estáticos, pero el HTML inicial está vacío) | M | ⬜ |

## Orden recomendado

```
Fase 0 ─► C2, C1 ─► C3, C4 ─► M3 ─► M1 ─► M2
```

Criterio de cierre: unitarios **y** e2e de lo nuevo, `npm test` y build en verde, Lighthouse sin bajar de 95,
documentación actualizada y escaparate sincronizado (`node scripts/sync-showcase.mjs`).
