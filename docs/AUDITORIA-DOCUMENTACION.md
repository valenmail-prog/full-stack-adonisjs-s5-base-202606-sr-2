# Auditoría de documentación del proyecto

> Artefacto de auditoría — Sesión 5.
> **Estado**: ⬜ pendiente de rellenar.
> Leyenda de estado: ✅ **Completa** · ⚠️ **Parcial/pobre** · ❌ **Inexistente** · ➖ **No aplica**

## Tabla de auditoría

| # | Tipo de documentación | Estado | Observación específica (1–2 líneas) | Ubicación / dónde mirar |
|---|---|---|---|---|
| 1 | **README de proyecto** — ¿permite a alguien nuevo arrancar desde cero (deps, `.env`, migraciones, servidor) sin preguntar? | ✅ **Completa** | Te guia paso a paso que instalar, como ejecutar los comandos, y los endpoints disponibles del backend.| `README.md`, `backend/README.md`, `docs/README.md` |
| 2 | **Arquitectura general** — ¿hay un doc que explique componentes y cómo se relacionan? |⚠️ **Parcial/pobre** |No existe doc de arquitectura dedicado; solo retazos en READMEs y CLAUDE.md. Además la doc miente sobre sí misma: docs/README y el README raíz anuncian un C4 y ADRs/diagramas que no existen. Debería haber un docs/architecture.md | ¿`docs/`? `CLAUDE.md` (sección "Stack"), `docs/PRD.md` |
| 3 | **Documentación de la API / endpoints** — ¿puede otro integrarse sin leer el código de rutas? |⚠️ **Parcial/pobre**  |No hay forma de request/response, no hay codigos de error, ni ejemplos. El backend/README solo lista nombres de controllers, cero endpoints. | `backend/start/routes.ts`, `backend/.adonisjs/` (¿OpenAPI?), ¿algún `.md`? |
| 4 | **Docstrings / comentarios (TSDoc/JSDoc)** — ¿útiles en controllers, services, modelos? |⚠️ **Parcial/pobre** |Comentarios desiguales: los controllers tienen cabeceras de ruta, pero estan incompletos no indican los parametros ni los returns, en otros directamente no hay comentarios como en user.ts | `backend/app/controllers/`, `backend/app/models/`, `backend/app/transformers/` |
| 5 | **Decisiones técnicas (ADRs)** — ¿existe registro del porqué de las decisiones? | ❌ **Inexistente** |No existe ningún ADR ni equivalente | ¿`docs/adr/`? ¿`docs/decisions/`? (buscar en todo el repo) |
| 6 | **Guía operacional** — ¿deploy, runbooks, troubleshooting? |❌ **Inexistente** | No hay guía operacional: ni deploy (sin Dockerfile/CI/config de prod), ni runbooks, ni troubleshooting, ni doc de logs/backup de la BD. El README solo cubre arranque local (dev), que ya se evalúa en el punto 1| ¿`docs/`? README, scripts en `package.json` |
| 7 | **Convenciones de código** — ¿doc / `CLAUDE.md` / `AGENTS.md` con naming, estructura, patrones? |⚠️ **Parcial/pobre** |Si bien existe un CLAUDE.md documenta solo la parte del backend, quedando la parte del frontend huerfana | `CLAUDE.md`, `AGENTS.md`, `docs/` |
| 8 | **OpenSpec y trazabilidad spec ↔ código** — ¿la spec está al día? ¿hay endpoints en la spec que no existan en el código o al revés? |⚠️ **Parcial/pobre** | La spec de users documenta GET /api/v1/users/active (usuarios activos en 24h vía last_seen_at, con 3 escenarios) que NO está implementado: users_controller.ts solo tiene index/show y no hay ruta en routes.ts.| `openspec/specs/**/spec.md` vs `backend/app/controllers/` y `backend/start/routes.ts` |

<!-- Filas extra: añade aquí cualquier otro tipo de doc que detectes (p. ej. CHANGELOG, licencia, .env.example, tests como documentación...) -->
| 9 | | | | |
| 10 | | | | |

---

## Top 3 carencias

1. La spec miente sobre la API: users/spec.md documenta GET /api/v1/users/active (con 3 escenarios) que no existe en el código
2. Documentación que anuncia lo que no existe (patrón recurrente): el README raíz y docs/README prometen C4, diagramas y ADRs; el CLAUDE.md afirma un AGENTS.md + symlink. Nada de eso existe → el índice desorienta.
3. Sin decisiones técnicas ni guía operacional: no hay ADRs (0 registro del porqué de SQLite, access tokens, patrón transformer) ni nada de deploy/runbooks/troubleshooting.

## Top 3 fortalezas

1. README de arranque local completo — backend + frontend, con generate:key y migraciones. (La que ya tenías.)
2. Convenciones de backend bien documentadas y accionables — el CLAUDE.md + backend/README fijan patrones claros (lógica en controllers, VineJS, transformer, subpath imports, sección "No hacer").
3. La spec de authentication está al día y es rigurosa — documenta los 4 endpoints de auth con requisitos + escenarios Gherkin e incluso los códigos de error (422/400/401), con trazabilidad perfecta contra el código.


