# Changelog

## [Unreleased](https://github.com/ciretorres/data-analysis-platform/compare/v1.3.0...HEAD)

## [1.3.0](https://github.com/ciretorres/data-analysis-platform/releases/tag/v1.3.0) (2026-12-08)

### ✨ Features

- feat: añadir endpoint upload con Pandas [`2667857`](https://github.com/ciretorres/data-analysis-platform/commit/2667857)
- feat: añadir composable useUpload y componentes FileUpload y DataSummary [`93670fd`](https://github.com/ciretorres/data-analysis-platform/commit/93670fd)
- feat: integrar sección "Procesar archivo" en index.vue con enlace en el menú [`fea14a0`](https://github.com/ciretorres/data-analysis-platform/commit/fea14a0)
- feat: añadir composable useDatasets con CRUD completo de datasets [`be3d6f9`](https://github.com/ciretorres/data-analysis-platform/commit/be3d6f9)
- feat: añadir componentes DatasetList, DatasetCard, DatasetForm, LoadingState y ErrorMessage [`c9f8b36`](https://github.com/ciretorres/data-analysis-platform/commit/c9f8b36)
- feat: integrar sección "Gestión de datasets" en index.vue con modal, mensajes y confirmación [`435ec85`](https://github.com/ciretorres/data-analysis-platform/commit/435ec85)
- feat: añadir enlace "Gestión de datasets" en el menú de navegación [`435ec85`](https://github.com/ciretorres/data-analysis-platform/commit/435ec85)

### 📦 Other Changes

- docs: añadiendo plantilla de AGENTS.md y prompt principal [`6034b99`](https://github.com/ciretorres/data-analysis-platform/commit/6034b99)
- docs: reorganizando la documentación por carpetas [`6ecd29b`](https://github.com/ciretorres/data-analysis-platform/commit/6ecd29b)
- docs: actualizando AGENTS.md [`b20083a`](https://github.com/ciretorres/data-analysis-platform/commit/b20083a)
- test: marcando la sección de error de la API como prueba [`d93cedb`](https://github.com/ciretorres/data-analysis-platform/commit/d93cedb)
- docs: condensando las notas de MEMORY.md [`1fc15ad`](https://github.com/ciretorres/data-analysis-platform/commit/1fc15ad)
- chore: migrando el frontend de npm a bun [`702de46`](https://github.com/ciretorres/data-analysis-platform/commit/702de46)
- docs: actualizando requisitos y comandos de instalación [`5bb2de4`](https://github.com/ciretorres/data-analysis-platform/commit/5bb2de4)
- docs: añadir spec, plan y tasks del nivel 5 [`4df3f53`](https://github.com/ciretorres/data-analysis-platform/commit/4df3f53)
- docs: documentar los conceptos del nivel 5 [`52335c7`](https://github.com/ciretorres/data-analysis-platform/commit/52335c7)
- docs: actualizar AGENTS.md y MEMORY.md [`086dac7`](https://github.com/ciretorres/data-analysis-platform/commit/086dac7)
- chore: actualizar comando super-commit [`b6a3ec5`](https://github.com/ciretorres/data-analysis-platform/commit/b6a3ec5)
- chore: actualizar comando super-commit [`e332057`](https://github.com/ciretorres/data-analysis-platform/commit/e332057)
- docs: actualizar constitución [`06bfd25`](https://github.com/ciretorres/data-analysis-platform/commit/06bfd25)
- docs: añadir spec, plan y tasks del nivel 4 [`5d6a7c3`](https://github.com/ciretorres/data-analysis-platform/commit/5d6a7c3)
- docs: documentar los conceptos del nivel 4 [`d700683`](https://github.com/ciretorres/data-analysis-platform/commit/d700683)
- docs: actualizar MEMORY.md con el cierre del nivel 4 [`5f245c6`](https://github.com/ciretorres/data-analysis-platform/commit/5f245c6)
- chore: actualizar agentes coordinator y planner [`a5edbc5`](https://github.com/ciretorres/data-analysis-platform/commit/a5edbc5)
- docs: añadir conceptos y spec del nivel 3 [`9842981`](https://github.com/ciretorres/data-analysis-platform/commit/9842981)

## [1.2.0](https://github.com/ciretorres/data-analysis-platform/releases/tag/v1.2.0) (2026-10-08)

### ✨ Features

- feat: añadir composable useApi y sección Estado de la API [`a2f127c`](https://github.com/ciretorres/data-analysis-platform/commit/a2f127c)
- feat: añadir endpoint /api/health y CORS [`4dfde0c`](https://github.com/ciretorres/data-analysis-platform/commit/4dfde0c)
- feat: ampliar /health y montar el router de datasets [`bbe9227`](https://github.com/ciretorres/data-analysis-platform/commit/bbe9227)
- feat: añadir router CRUD de datasets con lista en memoria [`58af64c`](https://github.com/ciretorres/data-analysis-platform/commit/58af64c)
- feat: añadir modelos Pydantic de Dataset [`abb1baf`](https://github.com/ciretorres/data-analysis-platform/commit/abb1baf)
- feat: añadir la interfaz del nivel 1 con componentes reutilizables [`0717693`](https://github.com/ciretorres/data-analysis-platform/commit/0717693)
- feat: añadir la página de bienvenida del nivel 0 al frontend [`ee07c9e`](https://github.com/ciretorres/data-analysis-platform/commit/ee07c9e)

### 🐛 Bug Fixes

- fix: usar ref de plantilla en FileUploader para que la pieza sea reutilizable [`90eefd3`](https://github.com/ciretorres/data-analysis-platform/commit/90eefd3)
- fix: crear el venv del backend en install:all y usar rutas directas en dev:backend [`8b88245`](https://github.com/ciretorres/data-analysis-platform/commit/8b88245)

### 📦 Other Changes

- chore: añadir los agentes de OpenCode para el flujo multiagente [`331ea4c`](https://github.com/ciretorres/data-analysis-platform/commit/331ea4c)
- docs: ampliar los conceptos de FastAPI y Uvicorn y unificarlos en docs/ [`d86f202`](https://github.com/ciretorres/data-analysis-platform/commit/d86f202)
- docs: cerrar la spec 002 con la verificación manual completada [`41cbcac`](https://github.com/ciretorres/data-analysis-platform/commit/41cbcac)
- docs: ampliar la spec 002 a .json y .pdf y registrar el avance [`d4a2fbf`](https://github.com/ciretorres/data-analysis-platform/commit/d4a2fbf)
- docs: añadir la documentación de conceptos del nivel 1 [`ff08fac`](https://github.com/ciretorres/data-analysis-platform/commit/ff08fac)
- docs: documentar el requisito de python3.12-venv y los atajos de scripts [`cf22a90`](https://github.com/ciretorres/data-analysis-platform/commit/cf22a90)
- chore: limpiar paquetes extraneous del lockfile del frontend [`94cf697`](https://github.com/ciretorres/data-analysis-platform/commit/94cf697)
- docs: registrar el fix de scripts en MEMORY.md [`2e6361a`](https://github.com/ciretorres/data-analysis-platform/commit/2e6361a)
- docs: actualizar MEMORY.md con specs, QA y nivel 0 [`5144034`](https://github.com/ciretorres/data-analysis-platform/commit/5144034)
- chore: ajustar el .gitignore a la estructura frontend/ y backend/ [`0ba30ae`](https://github.com/ciretorres/data-analysis-platform/commit/0ba30ae)
- docs: añadir plan y tasks de la spec 002 [`94771cf`](https://github.com/ciretorres/data-analysis-platform/commit/94771cf)
- docs: añadir plan, tasks y conceptos de la spec 001 [`8fba15e`](https://github.com/ciretorres/data-analysis-platform/commit/8fba15e)
- docs: aplicar la revisión QA a las specs 001 y 002 [`056ad5a`](https://github.com/ciretorres/data-analysis-platform/commit/056ad5a)
- chore: añadir skill spec-driven-development y comandos ssd [`1d9553e`](https://github.com/ciretorres/data-analysis-platform/commit/1d9553e)
- chore: añadir skill fastapi-python a nivel de proyecto [`520e2e9`](https://github.com/ciretorres/data-analysis-platform/commit/520e2e9)
- docs: añadir CHANGELOG.md y la regla de actualizarlo con cada commit [`88e01f9`](https://github.com/ciretorres/data-analysis-platform/commit/88e01f9)
- docs: registrar en MEMORY.md la constitución, specs y herramientas [`eaed727`](https://github.com/ciretorres/data-analysis-platform/commit/eaed727)
- docs: reorganizar AGENTS.md con spec primero y límites del nivel 1 [`7c3a835`](https://github.com/ciretorres/data-analysis-platform/commit/7c3a835)
- docs: añadir specs de los niveles 0 y 1 [`12ede70`](https://github.com/ciretorres/data-analysis-platform/commit/12ede70)
- docs: añadir constitución con 6 principios innegociables [`f072eb4`](https://github.com/ciretorres/data-analysis-platform/commit/f072eb4)
- docs: limpiar pendiente resuelto en MEMORY.md [`df1d3f5`](https://github.com/ciretorres/data-analysis-platform/commit/df1d3f5)
- docs: documentar skills, MCP context7 y reglas de nivel 0 [`b7586e5`](https://github.com/ciretorres/data-analysis-platform/commit/b7586e5)
- chore: añadir comandos personalizados de OpenCode [`aa9c738`](https://github.com/ciretorres/data-analysis-platform/commit/aa9c738)
- chore: configurar MCP context7 para documentación [`fc6c896`](https://github.com/ciretorres/data-analysis-platform/commit/fc6c896)
- chore: instalar skills del agente a nivel de proyecto [`48d29fa`](https://github.com/ciretorres/data-analysis-platform/commit/48d29fa)

## [1.1.0](https://github.com/ciretorres/data-analysis-platform/releases/tag/v1.1.0) (2026-10-02)

### ✨ Features

- feat: añadir la página de bienvenida del nivel 0 al frontend [`ee07c9e`](https://github.com/ciretorres/data-analysis-platform/commit/ee07c9e)

### 📦 Other Changes

- chore: añadir skill spec-driven-development y comandos ssd [`1d9553e`](https://github.com/ciretorres/data-analysis-platform/commit/1d9553e)
- chore: añadir skill fastapi-python a nivel de proyecto [`520e2e9`](https://github.com/ciretorres/data-analysis-platform/commit/520e2e9)
- chore: añadir comandos personalizados de OpenCode [`aa9c738`](https://github.com/ciretorres/data-analysis-platform/commit/aa9c738)
- chore: configurar MCP context7 para documentación [`fc6c896`](https://github.com/ciretorres/data-analysis-platform/commit/fc6c896)
- docs: reorganizar AGENTS.md con spec primero y límites del nivel 1 [`7c3a835`](https://github.com/ciretorres/data-analysis-platform/commit/7c3a835)
- docs: añadir specs de los niveles 0 y 1 [`12ede70`](https://github.com/ciretorres/data-analysis-platform/commit/12ede70)

## [1.0.0](https://github.com/ciretorres/data-analysis-platform/releases/tag/v1.0.0) (2026-09-30)

### ✨ Features

- feat: estructura inicial del proyecto con frontend Nuxt y backend FastAPI [`bb18df7`](https://github.com/ciretorres/data-analysis-platform/commit/bb18df7)
- feat: añadir AGENTS.md y MEMORY.md [`da4ea01`](https://github.com/ciretorres/data-analysis-platform/commit/da4ea01)
- feat: añadir package.json con versionado 1.0.0 [`be93088`](https://github.com/ciretorres/data-analysis-platform/commit/be93088)

### 📦 Other Changes

- docs: actualizar MEMORY.md con la creación del repo [`c7adcff`](https://github.com/ciretorres/data-analysis-platform/commit/c7adcff)
- docs: actualizar MEMORY.md con la versión 1.0.0 [`f963a18`](https://github.com/ciretorres/data-analysis-platform/commit/f963a18)
