# MEMORY.md

## Estado actual

- **Nivel**: 5 implementado (spec 006 — procesar CSV/JSON con Pandas)
- **Fase**: Cierre del nivel 5 — verificación manual completada
- **Versión**: 1.2.0
- **Última actualización**: 2026-10-10

## Decisiones técnicas

| Decisión | Por qué |
|----------|---------|
| Nuxt 4 con template minimal | Punto de partida simple, sin módulos extra |
| FastAPI + Uvicorn | API rápida con documentación automática Swagger |
| Entorno virtual en backend/venv | Aislar dependencias del sistema |
| Repositorio público en GitHub | Visibilidad y colaboración |
| Skill `fastapi` oficial (0.142.1) | Es la misma que trae el venv → sin desajuste de versión |
| Skill `nuxt` de `onmax/nuxt-skills` (2026.6.22) | Es la variante Nuxt 4.x; la de `antfu/skills` es Nuxt 5 y no coincide con `nuxt ^4.5.2` |
| Skills solo a nivel de proyecto | Reproducibles con `skills-lock.json` y `npx skills update`; nada global |
| MCP context7 (remoto) | Tener la documentación oficial de Nuxt 4 a mano, sin salir de la terminal |

## Pendiente

- Conectar frontend con backend (nivel futuro)
- Implementar CRUD de datos (nivel futuro)
- *(Opcional)* Tipos de respuesta en `main.py` según la skill `fastapi`

## Notas

- Flujo SDD completo en `specs/` (spec → QA → plan → tasks → implementación → verificación manual) para cada nivel.
- El detalle de cada nivel está en `docs/conceptos-nivel-*.md`, `specs/` y `CHANGELOG.md`; no se duplica aquí.
- Entorno actual (2026-12-08): venv recreado con Python 3.15, bun 1.4.5 como gestor del frontend (solo `bun.lock`), README actualizado.
