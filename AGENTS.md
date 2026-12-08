# AGENTS.md

## Descripción del proyecto

Plataforma web para cargar, procesar y visualizar archivos de datos CSV.
Proyecto educativo en desarrollo progresivo por niveles de aprendizaje.

## Stack tecnológico

| Capa | Tecnología |
|------|-----------|
| Frontend | Nuxt 4, Vue 3, Node.js 24+, Bun 1.4+ |
| Backend | Python 3.15+, FastAPI, Uvicorn |
| Control de versiones | Git, GitHub |
| Entorno | Ejecución local sin Docker (niveles 0-5) |

## Estructura del proyecto

```
data-analysis-platform/
├── specs/                  # Especificaciones por nivel (spec primero)
│   ├── 001-preparacion-entorno/
│   ├── 002-interfaz-frontend/
│   ├── 003-api-fastapi/
│   ├── 004-conexion-frontend-backend/
│   ├── 005-gestion-datos-frontend/
│   └── 006-procesar-csv-json-pandas/
├── frontend/               # Aplicación Nuxt (cliente)
│   ├── app/
│   │   ├── components/     # Componentes Vue (AppHeader, DatasetList, FileUpload, etc.)
│   │   ├── composables/    # Composables (useApi, useDatasets, useUpload)
│   │   ├── pages/          # Páginas (index.vue)
│   │   └── layouts/        # Layouts (default.vue)
│   ├── nuxt.config.ts      # Configuración de Nuxt
│   └── package.json        # Dependencias del frontend
├── backend/                # API FastAPI (servidor)
│   ├── app/
│   │   ├── main.py         # Aplicación FastAPI
│   │   ├── models/         # Modelos Pydantic (dataset.py)
│   │   └── routers/        # Routers (datasets.py, upload.py)
│   ├── requirements.txt    # Dependencias Python
│   └── venv/               # Entorno virtual (no subir a Git)
├── docs/                   # Documentación de conceptos por nivel
│   ├── constitución.md     # 6 principios innegociables
│   ├── conceptos-nivel-0.md
│   ├── conceptos-nivel-1.md
│   ├── conceptos-nivel-2.md
│   ├── conceptos-nivel-3.md
│   ├── conceptos-nivel-4.md
│   └── conceptos-nivel-5.md
├── .agents/skills/         # Skills del agente (fastapi, nuxt, accessibility, seo, find-skills)
├── .opencode/              # Comandos y configuración de OpenCode
├── docker-compose.yml      # Docker (solo futuras etapas)
├── .env.example            # Variables de entorno de ejemplo
├── .gitignore              # Archivos ignorados por Git
├── AGENTS.md               # Este archivo
├── MEMORY.md               # Memoria del proyecto
├── package.json            # Versionado del proyecto
└── README.md               # Documentación del proyecto
```

## Comandos principales

### Backend
```bash
cd backend
python3 -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### Frontend
```bash
cd frontend
bun install
bun run dev
```

### Atajos desde la raíz
```bash
bun run install:all   # frontend + venv del backend
bun run dev:backend   # http://localhost:8000
bun run dev:frontend  # http://localhost:3000
```

## Endpoints del backend

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | / | Mensaje de bienvenida |
| GET | /health | Estado del servidor |
| GET | /api/health | Estado de la API (con app_name, version, response_date) |
| GET | /docs | Documentación Swagger |
| GET | /api/datasets | Lista todos los datasets |
| GET | /api/datasets/{id} | Obtiene un dataset |
| POST | /api/datasets | Crea un dataset |
| PUT | /api/datasets/{id} | Actualiza un dataset (reemplazo completo) |
| DELETE | /api/datasets/{id} | Elimina un dataset |
| POST | /api/datasets/upload | Sube un archivo CSV/JSON y devuelve un resumen con Pandas |

## Variables de entorno

Ver `.env.example`. Necesarias:
- `BACKEND_HOST`: 0.0.0.0
- `BACKEND_PORT`: 8000
- `FRONTEND_PORT`: 3000
- `NUXT_PUBLIC_API_BASE`: http://localhost:8000

## Convenciones

- Código y comentarios en español
- Commits en español con formato descriptivo
- Separación estricta entre `frontend/` y `backend/`
- Nombres de archivos en snake_case (Python) y kebab-case (componentes Vue)
- Respetar la estructura de carpetas existente
- **No hacer commit ni push**: solo recomendar mensajes de commit para que el usuario los ejecute
- **Actualizar `CHANGELOG.md` con cada commit o versionado** (entrada con hash corto, categoría y enlace), excepto el propio commit que actualiza el changelog (no se agrega a sí mismo)

## 📐 Spec primero

- Antes de trabajar en un nivel, lee su spec en `specs/`.
- El código implementa la spec, nunca al revés.
- Si algo se convierte en una regla permanente, proponlo moverlo a este archivo.
- Al terminar una tarea, actualiza `MEMORY.md`.

## 🧰 Herramientas del agente

| Herramienta | Ámbito | Cuándo se usa |
|-------------|--------|---------------|
| Skill `fastapi` | `backend/` | Escribir o revisar código FastAPI |
| Skill `nuxt` | `frontend/` | Escribir o revisar código Nuxt |
| Skill `accessibility` | UI | Crear o auditar componentes, formularios, tablas |
| Skill `seo` | `frontend/` | Solo cuando existan páginas propias (nivel ≥ 1) |
| Skill `find-skills` | utilidad | Solo para descubrir e instalar otras skills |
| MCP `context7` | documentación | Consultar documentación oficial de Nuxt 4 / Vue / FastAPI |

Reglas de uso:
- Las skills son **referencia de estilo**, no permiso para ampliar el alcance.
- Mantener `uvicorn app.main:app --reload` como comando del backend.
- No crear `pages/`, `components/`, `server/` ni añadir uv/Ruff/OpenTelemetry/Nuxt UI por sugerencia de una skill.
- Actualizar con `npx skills update` y revisar el diff antes de commitear.
- Todas las skills son de proyecto; ninguna se instala con `-g`.
- La skill `nuxt` da el **estilo**; `context7` da la **API al día**. Si chocan, manda la documentación oficial.

## 🧠 Memoria

- Al empezar, lee `MEMORY.md` para conocer el estado del proyecto y las decisiones tomadas.
- Al terminar una tarea, actualiza el estado actual, las decisiones importantes (con su porqué) y errores a `MEMORY.md`.
- Mantén breve (máximo ~50 líneas): resume o elimina lo que no aporte.
- No guardes nunca datos sensibles (claves, tokens, datos personales).

## Niveles completados

| Nivel | Spec | Estado | Descripción |
|-------|------|--------|-------------|
| 0 | 001 | ✅ Completado | Preparación del entorno |
| 1 | 002 | ✅ Completado | Interfaz frontend estática |
| 2 | 003 | ✅ Completado | Backend FastAPI con CRUD de datasets |
| 3 | 004 | ✅ Completado | Conexión frontend-backend (CORS, useApi) |
| 4 | 005 | ✅ Completado | Gestión de datos desde el frontend (CRUD) |
| 5 | 006 | ✅ Completado | Procesar CSV/JSON con Pandas |

## Límites generales

- NO usar bases de datos *(temporal: por ahora)*
- NO añadir autenticación
- NO usar Docker *(temporal: por ahora)*
- NO añadir funcionalidades fuera del alcance de la spec
- ✅ Siempre: actualizar `MEMORY.md` al terminar cada tarea.
- ⚠️ Pregunta antes: crear archivos nuevos, cambiar el formato de los datos guardados.

## Verificación

Antes de dar por terminado cualquier cambio:
1. Backend responde en http://localhost:8000/
2. Frontend responde en http://localhost:3000/
3. Documentación API disponible en http://localhost:8000/docs
4. `git status` revisado: cambios pendientes identificados y mensajes de commit propuestos
5. MCP conectado *(solo si cambió `opencode.json`)*: desde la raíz, `opencode mcp list` → `✓ context7 connected`

## Dependencias del backend

| Paquete | Versión | Nivel |
|---------|---------|-------|
| fastapi | ≥0.100 | 2 |
| uvicorn | ≥0.20 | 2 |
| pydantic | ≥2.0 | 2 |
| pandas | ≥2.1 | 5 |
| python-multipart | ≥0.0.9 | 5 |
