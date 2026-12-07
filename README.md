[![CI](https://github.com/Genacanas/ingsoft3-tp01/actions/workflows/ci.yml/badge.svg)](https://github.com/Genacanas/ingsoft3-tp01/actions/workflows/ci.yml)

# Gestor de Tareas — Trabajo Integrador (Ing. Software 3)

Este repositorio contiene la aplicación **Gestor de Tareas** junto con su contenerización, orquestación, pipeline de CI/CD, infraestructura como código (IaC) y observabilidad (Backend en Python/FastAPI, Frontend en HTML/CSS/JS vanilla servido con Nginx como proxy reverso, y base de datos PostgreSQL).

---

## Requisitos Previos

Para ejecutar la aplicación localmente desde cero se requiere tener instalado:

* **[Docker Desktop](https://www.docker.com/products/docker-desktop/)** (Windows/Mac) o **Docker Engine + Docker Compose** (Linux).
* **Git** para clonar el repositorio.

---

## Guía de Arranque desde Cero

### 1. Clonar el Repositorio

```bash
git clone https://github.com/Genacanas/ingsoft3-tp01.git
cd ingsoft3-tp01
```

---

### 2. Configurar las Variables de Entorno

Antes de levantar los contenedores, crea el archivo `.env` a partir de la plantilla `.env.example`. El archivo `.env` contiene las credenciales de la base de datos y no está versionado en el repositorio.

```bash
cp .env.example .env
```

*(Opcional: puedes editar `.env` para cambiar la contraseña por defecto `DB_PASSWORD`.)*

---

### 3. Levantar el Sistema

#### Opción A: Compilación Local (`docker-compose.yml`)

Construye las imágenes de Backend y Frontend localmente mediante sus respectivos `Dockerfile`:

```bash
docker compose up -d --build
```

#### Opción B: Desde GitHub Container Registry (`docker-compose.registry.yml`)

Descarga e inicia directamente las imágenes públicas e inmutables publicadas en GHCR sin compilar localmente:

```bash
docker compose -f docker-compose.registry.yml up -d
```

---

## Accesos a la Aplicación

Una vez que los contenedores estén activos:

* **Frontend (Interfaz Web):** [http://localhost:3000](http://localhost:3000)
* **Backend API (Docs / Healthcheck):** [http://localhost:8080/docs](http://localhost:8080/docs) y [http://localhost:8080/health](http://localhost:8080/health)

---

## Verificación y Estado de los Servicios

Para verificar que los 3 contenedores estén corriendo y la base de datos en estado `healthy`:

```bash
docker compose ps
```

Para ver los logs en tiempo real:

```bash
# Todos los servicios
docker compose logs -f

# Solo backend
docker compose logs -f backend
```

---

## Detener el Sistema y Gestión de Persistencia

* **Apagado normal (conserva los datos en el volumen `db_data`):**

```bash
docker compose down
```

* **Apagado completo (elimina contenedores y volúmenes):**

```bash
docker compose down -v
```

---

## Documentación del Proyecto

* **[`decisiones.md`](./decisiones.md):** Registro de decisiones técnicas de los TPs 1 a 9 (Git, Docker/Compose, Planificación, CI, Testing, CD, E2E/Imagen inmutable, IaC y DevSecOps/Observabilidad).
* **[`evidencia.md`](./evidencia.md):** Evidencia de ejecución local, persistencia de datos e imágenes publicadas.
