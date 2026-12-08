# Data Analysis Platform

Plataforma web para cargar, procesar y visualizar archivos de datos CSV.

## Estructura del proyecto

```
data-analysis-platform/
├── frontend/          # Aplicación Nuxt (cliente)
├── backend/           # API FastAPI (servidor)
├── docker-compose.yml # Configuración Docker (futura)
├── .env.example       # Variables de entorno de ejemplo
└── README.md          # Este archivo
```

## Requisitos

- Python 3.15+ (probado con 3.15.0)
- Node.js 24+ (probado con v24.23.0)
- Bun 1.4+ (probado con 1.4.5; opcional si usas npm)

## Configuración inicial

### 1. Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/data-analysis-platform.git
cd data-analysis-platform
```

### 2. Configurar variables de entorno

```bash
cp .env.example .env
```

### 3. Backend

En Ubuntu/Debian instala primero el meta-paquete `python3-venv` (si no, `python3 -m venv` falla por falta de `ensurepip`). El paquete `-venv` debe coincidir con tu versión de `python3` (`python3 --version`):

```bash
sudo apt install python3-venv
```

```bash
cd backend
python3 -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### 4. Frontend

Con bun (recomendado):

```bash
cd frontend
bun install
bun run dev
```

O con npm:

```bash
cd frontend
npm install
npm run dev
```

### 5. Atajos desde la raíz

```bash
bun run install:all   # instala frontend y crea backend/venv con sus dependencias
bun run dev:backend   # levanta FastAPI en http://localhost:8000
bun run dev:frontend  # levanta Nuxt en http://localhost:3000
```

## Acceso

- Frontend: http://localhost:3000
- Backend API: http://localhost:8000
- Documentación API: http://localhost:8000/docs
