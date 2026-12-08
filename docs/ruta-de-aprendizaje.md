# Ruta de aprendizaje por niveles

## Nivel 0: Preparación del entorno

### Objetivo

Configurar el entorno de desarrollo y las herramientas necesarias para comprender la estructura general de una aplicación full stack y la arquitectura cliente-servidor.

### Conceptos

Frontend, Backend, API, Servidor, Cliente, Repositorio, Entorno virtual, Dependencias, Qué es frontend, Qué es backend, Qué es una API, Qué es una base de datos, Qué significa cliente-servidor, Qué función cumple Git, Qué diferencia existe entre desarrollo local y producción, Git, GitHub, Node.js, Python, Visual Studio Code, Vue, Nuxt, FastAPI, SQLite.

### Instrucciones

1. Instala Python y Node.js.
2. Crea una cuenta en GitHub.
3. Configura Git.
4. Crea un repositorio para el proyecto.
5. Crea dos carpetas principales:

```text
data-analysis-platform/
├── frontend/
└── backend/
```

6. Inicializa un proyecto Nuxt dentro de `frontend`.
7. Crea un entorno virtual de Python dentro de `backend`.
8. Instala FastAPI y Uvicorn.
9. Ejecuta un servidor básico de frontend y otro de backend.

### Resultado esperado

El frontend de Nuxt y el servidor de FastAPI deben ejecutarse correctamente en local.

La persona debe poder abrir una aplicación Nuxt en el navegador y visualizar una respuesta básica procedente de un servidor FastAPI.

---

## Nivel 1: Crear una interfaz frontend con Vue y Nuxt

### Objetivo

Construir una interfaz inicial utilizando Vue y Nuxt para la plataforma de análisis de datos.

### Funcionalidades

Crear una página de inicio que incluya:

- Nombre de la aplicación.
- Página de inicio.
- Menú de navegación.
- Sección de bienvenida.
- Título y descripción del proyecto.
- Tarjetas con métricas simuladas de ejemplo.
- Botón para cargar un archivo.
- Área reservada para gráficos.
- Diseño responsive básico.

### Instrucciones

- Utiliza componentes Vue.
- Separa la interfaz en componentes pequeños.
- Crea una página principal con Nuxt.
- Utiliza datos simulados inicialmente.
- Añade un diseño responsive.
- Explica la diferencia entre página y componente.

### Componentes sugeridos

```text
frontend/
├── components/
│   ├── AppHeader.vue
│   ├── MetricCard.vue
│   ├── FileUploader.vue
│   └── ChartPlaceholder.vue
├── pages/
│   └── index.vue
├── layouts/
│   └── default.vue
└── assets/
    └── css/
```

### Conceptos

Componentes, Props, Eventos, Estado reactivo, Estado local, Directivas de Vue, Renderizado condicional, Renderizado de listas, Rutas en Nuxt, Layouts, Diseño responsive.

### Resultado esperado

La persona debe poder construir una interfaz funcional utilizando datos estáticos, sin conectarla todavía a un backend.

## Nivel 2: Crear una API básica y sencilla con FastAPI

### Objetivo

Crear un backend sencillo y comprender cómo funciona una API REST y CRUD con FastAPI para administrar conjuntos de datos.

### Entidad principal

La primera entidad será `Dataset`.

Cada conjunto de datos puede incluir:

```json
{
  "id": 1,
  "name": "Ventas mensuales",
  "description": "Datos de ventas del año actual",
  "file_name": "ventas.csv",
  "created_at": "2026-09-29"
}
```

### Endpoint inicial(es)

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/health` | Estado del servidor |
| GET | `/api/datasets` | Obtener todos los conjuntos de datos |
| GET | `/api/datasets/{id}` | Obtener un conjunto específico |
| POST | `/api/datasets` | Crear un conjunto de datos |
| PUT | `/api/datasets/{id}` | Actualizar un conjunto |
| DELETE | `/api/datasets/{id}` | Eliminar un conjunto |

### Respuesta esperada

```json
{
  "status": "ok",
  "message": "API funcionando correctamente",
  "version": "1.0.0"
}
```

### Tareas

- Crear una aplicación FastAPI.
- Crear una ruta de comprobación.
- Ejecutar el servidor con Uvicorn.
- Consultar la documentación automática.
- Probar el endpoint.
- Explicar los códigos de estado HTTP.
- Comienza utilizando una lista en memoria.
- Define modelos de entrada y salida con Pydantic.
- Valida los datos recibidos.
- Utilizar una lista en memoria.
- Crear operaciones CRUD.
- Utiliza códigos de estado HTTP apropiados.
- Probar los endpoints.
- Documenta cada endpoint.
- Prueba la API con la documentación automática de FastAPI.

### Conceptos

Qué es una API REST, CRUD, Rutas, Parámetros, Parámetros de ruta, Cuerpos de petición, Validación de datos, Respuestas HTTP, Códigos de estado HTTP, Métodos HTTP, Separación entre modelos y rutas, JSON, Códigos de estado, Documentación automática, Servidor de desarrollo.

### Resultado esperado

La persona debe poder crear, consultar, actualizar y eliminar conjuntos de datos mediante una API.

## Nivel 3: Conectar el frontend de Nuxt con FastAPI

### Objetivo

Consumir información del backend desde el frontend.

### Funcionalidades

Crear una API sencilla que devuelva:

- Nombre de la aplicación.
- Estado del servidor.
- Versión de la API.
- Fecha de respuesta.

Después, mostrar esa información en la aplicación Nuxt.

### Backend inicial

Crear un endpoint:

```text
GET /api/health
```

Respuesta esperada:

```json
{
  "status": "ok",
  "message": "API funcionando correctamente",
  "version": "1.0.0"
}
```

### Frontend

Desde Nuxt:

- Realiza una petición al endpoint.
- Muestra un estado de carga.
- Muestra un mensaje de error si la API no responde.
- Presenta los datos cuando la petición sea exitosa.

### Tareas

- Realizar una petición desde Nuxt.
- Mostrar un estado de carga.
- Mostrar un mensaje de error.
- Mostrar la respuesta de la API.
- Explicar CORS.
- Utilizar variables de entorno para la URL de la API.

### Composable sugerido

```text
frontend/
└── composables/
    └── useApi.ts
```

### Conceptos

Peticiones HTTP, Métodos GET y POST, JSON, `fetch`, Composables, Variables de entorno, Estados de carga, Manejo de errores, CORS, Comunicación frontend-backend.

### Resultado esperado

La persona debe comprender cómo una aplicación Vue obtiene información de un servidor externo.

## Nivel 4: Mostrar y gestionar datos desde Nuxt

### Objetivo

Crear una interfaz completa para consumir la API de conjuntos de datos.

### Funcionalidades

En el frontend:

- Mostrar una lista de conjuntos de datos.
- Crear un nuevo conjunto.
- Editar un conjunto.
- Eliminar un conjunto.
- Mostrar mensajes de éxito y error.
- Mostrar estados de carga.
- Actualizar la interfaz después de cada operación.

### Componentes sugeridos

```text
frontend/components/
├── DatasetList.vue
├── DatasetCard.vue
├── DatasetForm.vue
├── LoadingState.vue
└── ErrorMessage.vue
```

### Composable sugerido

```text
frontend/composables/
└── useDatasets.ts
```

### Instrucciones

- Utiliza composables para separar la lógica de las peticiones.
- Crea un composable llamado `useDatasets`.
- Evita colocar toda la lógica en una sola página.
- Usa formularios controlados.
- Valida los campos antes de enviarlos.

### Conceptos

Formularios, Estado reactivo, Componentes reutilizables, Actualización de datos, Composables de Nuxt, Separación entre lógica y presentación, Manejo de errores del servidor.

### Resultado esperado

La persona debe tener una aplicación frontend conectada a una API REST funcional.

## Nivel 5: Procesar archivos CSV o JSON con Python y Pandas

### Objetivo

Permitir que el usuario cargue un archivo CSV o JSON y consultar información básica sobre sus datos. Incorporar los conocimientos de análisis de datos utilizando Pandas.

### Endpoint

```http
POST /api/datasets/upload
```

### Funcionalidades

Permitir que el usuario:

- Cargue un archivo CSV o JSON.
- Obtener el número de filas.
- Obtener el número de columnas.
- Visualice las primeras filas.
- Obtener los nombres de las columnas.
- Obtener los tipos de datos.
- Identificar valores nulos.
- Calcular estadísticas descriptivas.
- Identifique valores nulos.

### Endpoint sugerido

```text
POST /api/datasets/upload
```

El endpoint debe:

1. Recibir un archivo CSV o JSON.
2. Validar su extensión.
3. Validar el tamaño.
4. Leerlo con Pandas.
5. Generar un resumen.
6. Devolver los resultados al frontend.

### Respuesta esperada

```json
{
  "file_name": "ventas.csv",
  "rows": 1250,
  "columns": 8,
  "column_names": [
    "date",
    "product",
    "category",
    "price",
    "quantity"
  ],
  "missing_values": {
    "date": 0,
    "product": 3,
    "category": 0,
    "price": 5,
    "quantity": 0
  }
}
```

### Conceptos

Subida de archivos, `FormData`, `UploadFile`, Lectura de archivos con Pandas, DataFrames, Estadística descriptiva, Validación de archivos, Serialización de datos, Tratamiento de errores.

### Resultado esperado

La aplicación debe permitir cargar un CSV o JSON y mostrar un resumen básico de sus datos.

## Nivel 6: Crear visualizaciones de datos

### Objetivo

Mostrar gráficos utilizando los datos procesados con Python.

### Funcionalidades

Incorporar:

- Gráfico de barras.
- Gráfico de líneas.
- Histograma.
- Gráfico circular opcional.
- Filtros por columna.
- Selección del tipo de gráfico.
- Selección de métricas.
- Agrupación de datos.

### Tecnologías posibles

#### Opción recomendada

- Backend: Pandas y Plotly.
- Frontend: Plotly.js, d3.js, three.js, tanstack charts o una librería compatible con Vue.

#### Alternativa sencilla

- Backend: calcular los datos agregados.
- Frontend: construir los gráficos utilizando Chart.js, d3.js o tanstack charts.

### Flujo

```text
Archivo CSV o JSON
    ↓
FastAPI recibe el archivo
    ↓
Pandas procesa los datos
    ↓
La API devuelve datos agregados
    ↓
Nuxt muestra los gráficos
```

### Instrucciones

- No envíes datos innecesarios al frontend.
- Realiza las agregaciones en el backend cuando sea conveniente.
- Permite seleccionar una columna para el eje X.
- Permite seleccionar una métrica para el eje Y.
- Explica cómo se transforma un DataFrame en JSON.

### Tareas

- Agrupar datos con Pandas.
- Crear endpoints para agregaciones.
- Devolver los datos en formato JSON.
- Mostrar los resultados mediante Chart.js, d3.js, tanstack charts o Plotly.
- Añadir filtros en el frontend.

### Conceptos

Agrupaciones con Pandas, Agregaciones, Transformación de datos, Series temporales, Visualización interactiva, Parámetros de consulta, Diseño de dashboards.

### Resultado esperado

La persona debe poder cargar datos y explorarlos mediante gráficos interactivos.

## Nivel 7: Incorporar una base de datos SQLite y migrar a PostgreSQL

### Objetivo

Persistir los datos y dejar de utilizar listas en memoria para sustituir los datos almacenados por una base de datos. Utilizar PostgreSQL como base de datos principal del proyecto.

### Progresión recomendada

1. SQLite para comprender el concepto.
2. PostgreSQL para preparar el proyecto para producción.

### Entidades iniciales

```text
users
datasets
analyses
```

Tabla `users`

```text
id
name
email
password_hash
created_at
```

### Tabla `datasets`

```text
id
name
description
file_name
file_path
created_at
user_id
```

### Tabla `analyses`

```text
id
dataset_id
analysis_type
result
created_at
```

### Instrucciones

- Define las entidades.
- Establece relaciones entre tablas.
- Crea migraciones.
- Implementa operaciones CRUD.
- Gestiona errores de conexión.
- Evita guardar archivos grandes directamente en la base de datos.
- Guarda inicialmente los archivos en el sistema local.

### Tareas

- Configurar SQLite.
- Crear modelos de base de datos.
- Crear tablas.
- Crear relaciones.
- Implementar operaciones CRUD.
- Crear migraciones.
- Gestionar errores de conexión.
- Guardar metadatos de los archivos.
- Instalar PostgreSQL.
- Crear la base de datos.
- Configurar la cadena de conexión.
- Utilizar variables de entorno.
- Migrar los modelos desde SQLite.
- Añadir restricciones.
- Consultar datos relacionados.
- Utilizar campos JSON cuando sea necesario para guardar resultados variables.

### Conceptos

Bases de datos relacionales, Persistencia de datos, Tablas, Claves primarias, Claves foráneas, Relaciones, ORM, Migraciones, Consultas, PostgreSQL, Esquemas relacionales, Índices, Restricciones, JSONB, Transacciones, Paginación.

### Resultado esperado

Los conjuntos de datos y análisis deben conservarse aunque se reinicie el servidor.

## Nivel 8: Añadir y diseñar una aplicación de autenticación y autorización

### Objetivo

Permitir que cada usuario gestione sus propios datos. Añadir usuarios y control de acceso.

### Funcionalidades

- Registro de usuarios.
- Inicio de sesión.
- Cierre de sesión.
- Hashing de contraseñas.
- Contraseñas cifradas.
- Tokens o cookies seguras.
- Tokens de autenticación.
- Rutas protegidas.
- Asociación entre usuarios y conjuntos de datos.
- Control de permisos.
- Restricción de acceso a datos privados.


### Endpoints

| Método | Endpoint              | Descripción            |
|--------|-----------------------|------------------------|
| POST   | `/api/register`       | Registrar un usuario      |
| POST   | `/api/auth/login`     | Iniciar sesión         |
| GET    | `/api/auth/me`        | Obtener el usuario actual |
| POST   | `/api/auth/logout`    | Cerrar sesión          |

### Instrucciones

- Explica la diferencia entre autenticación y autorización.
- Utiliza buenas prácticas para guardar contraseñas.
- No almacenes contraseñas en texto plano.
- Protege los endpoints privados.
- Implementa middleware o dependencias de autorización.
- Protege las páginas privadas de Nuxt.

### Reglas

- Nunca guardar contraseñas en texto plano.
- Validar todos los datos recibidos.
- Explicar las decisiones de seguridad.
- Proteger los endpoints privados.
- Evitar exponer información sensible.

### Conceptos

- Autenticación.
- Autorización.
- Hashing.
- Tokens.
- Cookies.
- Sesiones.
- Rutas protegidas.
- Roles y permisos.

### Resultado esperado

Cada usuario debe poder acceder únicamente a sus propios conjuntos de datos y análisis.

## Nivel 9: Depurar errores del sistema

### Objetivo

Aprender a identificar, analizar y corregir problemas en las distintas capas de la aplicación del frontend, backend y base de datos.

### Tipos de errores que deben practicarse

- La API no responde.
- El frontend muestra una pantalla vacía.
- El archivo no se carga correctamente.
- La respuesta JSON tiene un formato inesperado.
- Existe un error de CORS.
- La consulta a la base de datos falla.
- El gráfico no se muestra.
- La autenticación expira.
- La aplicación funciona localmente pero falla en producción.

### Método de depuración

1. Reproducir el error.
2. Leer el mensaje de error.
3. Identificar en qué capa ocurre.
4. Revisar los datos enviados.
5. Revisar la respuesta recibida.
6. Aislar el componente defectuoso.
7. Crear una hipótesis.
8. Aplicar una solución.
9. Comprobar la solución.
10. Añadir una prueba para evitar la regresión.

### Capas que deben analizarse

```text
Interfaz Nuxt
    ↓
Petición HTTP
    ↓
API FastAPI
    ↓
Lógica Python
    ↓
Base de datos (PostgreSQL)
```

### Resultado esperado

La persona debe aprender a diagnosticar errores en lugar de limitarse a copiar soluciones.

## Nivel 10: Crear pruebas automatizadas

### Objetivo

Verificar que la aplicación funciona correctamente y evitar regresiones.

### Pruebas del backend

Utilizar:

- pytest
- HTTPX
- FastAPI TestClient

Probar:

- Creación de usuarios.
- Inicio de sesión.
- Creación de conjuntos de datos.
- Validación de archivos.
- Procesamiento de CSV.
- Respuestas de error.
- Permisos de acceso.

### Pruebas del frontend

Utilizar:

- Vitest
- Vue Test Utils

Probar:

- Renderizado de componentes.
- Formularios.
- Estados de carga.
- Mensajes de error.
- Interacciones del usuario.
- Peticiones simuladas.

### Pruebas end-to-end

Utilizar opcionalmente:

- Playwright

Probar un flujo completo:

```text
Registrar usuario
    ↓
Iniciar sesión
    ↓
Cargar CSV
    ↓
Consultar estadísticas
    ↓
Crear gráfico
    ↓
Cerrar sesión
```

### Reglas

- Separar la lógica de análisis de las rutas de la API.
- Validar los datos antes de realizar predicciones.
- Explicar las métricas utilizadas.
- Mostrar las limitaciones del modelo.
- Evitar presentar una predicción como certeza.
- Guardar los resultados importantes en PostgreSQL.

### Estructura sugerida

```text
backend/
├── app/
│   ├── api/
│   ├── models/
│   ├── schemas/
│   ├── services/
│   ├── database/
│   └── data_science/
│       ├── preprocessing.py
│       ├── training.py
│       ├── evaluation.py
│       └── prediction.py
```


### Resultado esperado

La aplicación debe contar con una base de pruebas que compruebe sus funcionalidades principales.

## Nivel 11: Introducir Docker

### Objetivo

Ejecutar el proyecto en entornos reproducibles.

Docker no debe introducirse desde el primer día. Primero debe comprenderse cómo funciona la aplicación localmente.

### Progresión

#### Primera etapa

```text
Nuxt local
FastAPI local
SQLite local
```

#### Segunda etapa

```text
Nuxt local
FastAPI local
PostgreSQL en Docker
```

#### Tercera etapa

```text
Nuxt en Docker
FastAPI en Docker
PostgreSQL en Docker
```

#### Cuarta etapa

```text
Docker Compose
    ├── frontend
    ├── backend
    └── postgres
```

### Tareas

- Crear un `Dockerfile` para FastAPI.
- Crear un `Dockerfile` para Nuxt.
- Crear un archivo `docker-compose.yml`.
- Configurar variables de entorno.
- Crear volúmenes para PostgreSQL.
- Configurar redes internas.
- Ejecutar migraciones dentro del contenedor.
- Revisar logs.
- Detener y reiniciar los servicios.

### Estructura sugerida

```text
data-analysis-platform/
├── frontend/
│   └── Dockerfile
├── backend/
│   └── Dockerfile
├── docker-compose.yml
├── .env.example
└── README.md
```

## Nivel 12: Optimizar la aplicación

### Objetivo

Mejorar el rendimiento, la velocidad, estabilidad y mantenibilidad del proyecto.

### Frontend

- Optimizar imágenes y recursos.
- Reducir peticiones innecesarias.
- Utilizar carga diferida.
- Implementar paginación.
- Evitar renderizados innecesarios.
- Separar componentes grandes.
- Mostrar y gestionar adecuadamente los estados de carga.

### Backend

- Validar tamaños de archivos.
- Utilizar procesamiento por lotes.
- Procesar archivos grandes por partes.
- Implementar paginación.
- Optimizar consultas.
- Añadir índices.
- Añadir caché cuando sea apropiado.
- Controlar errores.
- Registrar eventos importantes.

### Análisis y ciencia de datos

- Evitar cargar archivos enormes completamente en memoria.
- Utilizar procesamiento por partes.
- Seleccionar únicamente las columnas necesarias.
- Reducir tipos de datos cuando sea posible.
- Separar tareas pesadas del ciclo normal de una petición.

### Resultado esperado

La aplicación debe mantener un comportamiento estable incluso cuando aumente el volumen de datos.

## Nivel 13: Preparar el despliegue

### Objetivo

Publicar la aplicación en un entorno de producción.

### Componentes

```text
Frontend Nuxt
    ↓
Backend FastAPI
    ↓
Base de datos PostgreSQL
    ↓
Almacenamiento de archivos
```

### Tareas

- Crear variables de entorno.
- Configurar PostgreSQL.
- Separar configuración de desarrollo y producción.
- Crear un archivo Dockerfile para el backend.
- Crear un archivo Dockerfile para el frontend.
- Utilizar Docker Compose.
- Configurar migraciones.
- Configurar logs.
- Configurar copias de seguridad.
- Configurar el almacenamiento de archivos.
- Revisar CORS.
- Configurar HTTPS.
- Implementar integración continua.
- Automatizar pruebas y despliegues.
- Ejecutar el backend mediante un servidor apropiado.
- Construir el frontend para producción.
- Utilizar Docker Compose o una plataforma de contenedores.

### Arquitectura

```text
Usuario
    ↓
Frontend Nuxt
    ↓
FastAPI
    ↓
PostgreSQL
    ↓
Almacenamiento de archivos
```


### Resultado esperado

La aplicación debe poder ejecutarse fuera del entorno local de forma reproducible y segura.