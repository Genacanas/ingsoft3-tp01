# Registro de Decisiones Técnicas — Trabajo Integrador (TP1 a TP9)

## Enlaces Rápidos

| Recurso | Referencia / URL |
|---|---|
| **Repositorio** | https://github.com/Genacanas/ingsoft3-tp01 |
| **Paquete Backend (GHCR)** | https://github.com/Genacanas/ingsoft3-tp01/pkgs/container/ingsoft3-tp01-backend (tags inmutables `sha-<commit>`) |
| **Paquete Frontend (GHCR)** | https://github.com/Genacanas/ingsoft3-tp01/pkgs/container/ingsoft3-tp01-frontend (tags inmutables `sha-<commit>`) |
| **QA Frontend (vivo)** | https://front-qa-vvvs.onrender.com |
| **QA API (vivo)** | https://api-qa-h097.onrender.com |
| **PROD Frontend (vivo)** | https://front-prod-tfut.onrender.com |
| **PROD API (vivo)** | https://api-prod-3ip5.onrender.com |
| **TP5 — Corrida verde con coverage** | https://github.com/Genacanas/ingsoft3-tp01/actions/runs/35616872359 |
| **TP6 — Corrida PR (publish salteado)** | https://github.com/Genacanas/ingsoft3-tp01/actions/runs/36755906081 |
| **TP6 — Corrida `main` (publicó y desplegó)** | https://github.com/Genacanas/ingsoft3-tp01/actions/runs/36766168440 |
| **TP7 — Corrida fallida (Integración 🟢 / E2E 🔴)** | https://github.com/Genacanas/ingsoft3-tp01/actions/runs/38500864916 |
| **TP7 — Corrida exitosa hasta PROD** | https://github.com/Genacanas/ingsoft3-tp01/actions/runs/38502481406 |

---

## TP01 — Control de Versiones con Git y GitHub

### 1. Por qué Git no pudo resolver el conflicto solo
Git opera con un modelo de grafo acíclico dirigido (DAG) de commits y realiza un **merge de 3 vías** (*three-way merge*): compara los dos snapshots de las puntas de rama (`feature/version-a` y `feature/version-b`) contra su **ancestro común** (*merge base*). Cuando ambas ramas modifican **la misma línea** (o líneas adyacentes) de manera incompatible respecto al ancestro común, Git no tiene un criterio semántico seguro para elegir cuál versión representa la intención correcta del negocio; por eso detiene el merge y marca el conflicto para que una persona decida el contenido final.

**Cómo evitarlo:** Antes de editar o pushear cambios sobre una zona compartida, sincronizar la rama local con `main` (`git fetch origin && git merge origin/main`) luego de que se integre el primer PR, o dividir el trabajo en módulos/archivos independientes.

### 2. Problemas encontrados y cómo se solucionaron
El flujo completo de ramas, Pull Requests y resolución manual del conflicto en el editor de Git funcionó según lo esperado, manteniendo `main` protegida mediante Pull Requests obligatorios.

### 3. Declaración de uso de IA
No se utilizó IA en este TP; se trabajó únicamente con la guía `.md` y el material de la cátedra.

---

## TP02 — Contenedores y Orquestación (Docker y Docker Compose)

### 1. Elección de la app del semestre
- **Aplicación:** Gestor de Tareas (To-Do List con prioridades, fecha de vencimiento/SLA y métricas).
- **Backend:** Python 3.11 con FastAPI + SQLAlchemy.
- **Frontend:** HTML5, CSS3 y JavaScript vanilla (sin framework pesado), servido por Nginx.
- **Base de Datos:** PostgreSQL 16.
- **Justificación contra los 5 criterios de selección:**
  1. **Arquitectura cliente-servidor con persistencia real:** Separa claramente frontend estático/proxy, API REST (`/api/tareas`, `/api/metricas`, `/health`) y base relacional PostgreSQL.
  2. **Lógica de negocio verificable:** Incluye cálculo de vencimientos por prioridad (SLA), validación de títulos y métricas de cumplimiento, lo que permite escribir tests unitarios, de integración y E2E significativos.
  3. **Liviana para entornos gratuitos (Free Tier):** Arranca rápido y consume poca memoria en Docker local, CI y Render (512 MB RAM).
  4. **Contenerización limpia:** Cada componente se empaqueta con una imagen oficial mínima sin dependencias innecesarias.
  5. **E2E automatizable:** Su interfaz HTML/JS pura posee selectores estables y predecibles para Playwright.

### 2. Decisiones de contenerización
- **Imágenes base:**
  - `python:3.11-slim` para backend: reduce el tamaño frente a la imagen completa de Python manteniendo compatibilidad con ruedas binarias como `psycopg2-binary`.
  - `node:22-alpine` para etapas de build/test de frontend y `nginx:alpine` para runtime: imagen final de pocos MB orientada únicamente a servir estáticos y actuar como proxy reverso.
  - `postgres:16-alpine` para la base de datos en Compose local.
- **Multi-stage builds (`builder` / `test` / `runtime`):**
  - En `backend/Dockerfile`: `builder` instala dependencias en `/install`; `test` ejecuta `pytest` con cobertura; `runtime` copia solo `/install` y los archivos `.py` de la aplicación (`COPY *.py ./`), excluyendo herramientas de test y el directorio `tests/` de la imagen productiva para reducir tamaño y superficie de ataque.
  - En `frontend/Dockerfile`: `build` instala dependencias con `npm ci` y prepara `/app/dist` con los estáticos productivos (`index.html`, `app.js`, `style.css`); `test` hereda de `build` para correr Vitest; `runtime` (`nginx:alpine`) copia únicamente `default.conf.template` y `--from=build /app/dist /usr/share/nginx/html`.
- **Archivos `.dockerignore`:** `backend/.dockerignore` excluye `venv/`, `.venv/`, `__pycache__/`, `*.pyc`, `.pytest_cache/`, `.coverage`, `*.db` y `TestResults/` (manteniendo `tests/` para la etapa `test`). `frontend/.dockerignore` excluye `node_modules/`, `dist/`, `.git/`, `playwright-report/`, `test-results/` y `coverage/`.
- **Persistencia, red y healthcheck en Compose:**
  - Volumen nombrado `db_data:/var/lib/postgresql/data` para conservar los datos entre reinicios (`docker compose down` vs `down -v`).
  - Resolución DNS interna de la red de Compose: el backend se conecta al host `db:5432` y Nginx proxya `/api` hacia `http://backend:8080`.
  - `depends_on` con `condition: service_healthy` sobre `pg_isready -U postgres` en `db`, garantizando que el backend no intente abrir conexiones cuando el contenedor ya inició pero Postgres aún no acepta tráfico.
- **Secretos y Registry:** Las credenciales locales (`DB_PASSWORD`) se cargan desde `.env` (ignorado por Git) documentado en `.env.example`. `docker-compose.registry.yml` apunta a las imágenes inmutables del proyecto en GHCR (`ghcr.io/genacanas/ingsoft3-tp01-backend:sha-...` y `ghcr.io/genacanas/ingsoft3-tp01-frontend:sha-...`).

### 3. Problemas encontrados y soluciones
- **Proxy inverso `/api` en Nginx entre entornos:** En Docker Compose el backend responde en `backend:8080`, mientras que en Render responde por HTTPS externo. Se resolvió usando `default.conf.template` con `envsubst` nativo de `nginx:alpine` y las variables `BACKEND_URL` y `DNS_RESOLVER`.
- **Condición de carrera al iniciar Backend antes que PostgreSQL:** `depends_on: [db]` simple solo espera a que el proceso arranque, no a que la BD esté lista. Se agregó `healthcheck` con `pg_isready` y `condition: service_healthy`.
- **Aislamiento de artefactos en imágenes finales:** Se incorporó `backend/.dockerignore`, se restringió el `COPY` final del backend a `*.py` y se convirtió `frontend/Dockerfile` a multi-stage real con `COPY --from=build /app/dist`.

### 4. Declaración de uso de IA
Se utilizó IA para consultar sintaxis de `Dockerfile` multi-stage, configuración de `nginx:alpine` con `default.conf.template` y redacción inicial de `README.md`. Todas las configuraciones fueron probadas levantando el stack completo y verificando persistencia y endpoints.

---

## TP03 — Planificación y Trazabilidad

### 1. Duración del Sprint
Se fijó una duración de **2 semanas** para alinear las iteraciones con el calendario de entregas de la materia, manteniendo entregas incrementales frecuentes.

### 2. Límite de Trabajo en Progreso (WIP Limit)
Se estableció un límite de **2 tarjetas** en la columna *In Progress*. Siguiendo la regla para trabajo individual ($1\text{ persona} + 1$), permite avanzar en un ítem sin acumular trabajo inconcluso y deja margen si una tarea queda bloqueada esperando revisión.

### 3. Diagnóstico de la Historia Mal Escrita
- **Por qué está mal:** *"Como desarrollador quiero crear la tabla usuarios"* es una **tarea técnica disfrazada**. No describe un incremento de valor observable por un usuario final ni justifica el beneficio funcional.
- **Cómo se reescribió:** *"Como usuario registrado quiero iniciar sesión con credenciales para acceder a mi panel personal de tareas."*

### 4. Problemas encontrados y soluciones
Se optó por gestionar el tablero desde la interfaz web de GitHub Projects para vincular correctamente jerarquías (épica → historia → sub-issues) y configurar el WIP limit sin fricciones de autenticación local de CLI.

### 5. Declaración de uso de IA
Se utilizó IA como asistente conceptual para estructurar la jerarquía (Épica → Historia → Tareas) y articular las justificaciones ágiles. **Verificación:** se comprobó manualmente en el tablero público de GitHub Projects que existieran épica, historia con criterios de aceptación verificables, tareas, bug, sprint asignado, WIP=2 y vinculación real mediante `Closes #10` en el PR #13.

---

## TP04 — Integración Continua (Pipelines as Code)

### 1. Estructura del Pipeline
Se configuraron dos jobs independientes en paralelo: `build-backend` y `build-frontend`.
- **Por qué en paralelo:** Minimiza el tiempo total del pipeline y valida de forma aislada ambos servicios en runners efímeros de `ubuntu-latest`.
- **Triggers:** `pull_request` hacia `main` (para validar antes de mergear) y `push` sobre `main` (para actualizar el estado del badge, publicar imágenes y refrescar el cache).

### 2. Construcción basada en Dockerfile
El pipeline ejecuta `docker/build-push-action` utilizando los `Dockerfile` de `backend/` y `frontend/` en lugar de duplicar comandos de build directamente en el YAML. Esto mantiene una **única fuente de verdad**: evita divergencias entre lo que corre en CI y la imagen que luego se despliega.

### 3. Estrategia de Cache de Capas
Se configuró cache de BuildKit en GitHub Actions (`type=gha`) mediante `docker/setup-buildx-action`:
- **Capas reutilizadas:** En backend, la instalación de dependencias (`COPY requirements.txt .` + `RUN pip install --prefix=/install -r requirements.txt`); en frontend, `COPY package*.json ./` + `RUN npm ci`. Mientras estos manifiestos no cambien, Buildx reutiliza las capas cacheadas.
- **Capas no reutilizadas:** Las instrucciones `COPY . .` / `COPY *.py ./` y la generación de `/app/dist` cuando cambia el código fuente de la app.
- **Si el cache desaparece o expira:** El pipeline no se rompe; Docker reconstruye todas las capas desde cero tomando más tiempo, pero produciendo exactamente el mismo resultado.

### 4. Problemas encontrados y soluciones
- **Conflicto de cache entre jobs:** Inicialmente ambos jobs compartían scope. Se resolvió separando `scope=backend`, `scope=backend-test`, `scope=frontend` y `scope=frontend-test`.
- **Bloqueo por rama desactualizada (`strict: true`):** La protección de `main` exige que la rama del PR esté actualizada con `main` antes del merge. Se resolvió usando **Update branch** en GitHub para validar el resultado ya integrado.

### 5. Declaración de uso de IA
Se utilizó IA para estructurar los triggers y pasos iniciales de `.github/workflows/ci.yml` y diagnosticar las reglas de branch protection. Cada cambio fue verificado directamente en las ejecuciones de GitHub Actions y en los logs de cada PR.

---

## TP05 — Testing y Calidad Automatizada

### 1. Lógica elegida para testear
- **Backend:** Se extrajo la lógica pura a `backend/logica.py` (`calcular_vencimiento`, `validar_titulo`, `categorizar_tarea`) y se creó `backend/servicios.py` (`ServicioDeTareas` con inyección de `INotificador`). Son las reglas de negocio centrales de SLA y validación de entrada.
- **Frontend:** Se extrajo a `frontend/src/lib/tareas.js` (`validarTitulo` y `pendientesDe` con cliente HTTP inyectable).

### 2. Herramientas por stack

| Concepto | Backend (Python) | Frontend (JavaScript) |
|---|---|---|
| Runner de tests | `pytest` (`python -m pytest`) | `vitest` (`npm run test:ci`) |
| Tests parametrizados | `@pytest.mark.parametrize` | `it.each([...])` |
| Test Doubles (Mocks) | `unittest.mock.Mock` | `vi.fn()` |
| Cobertura (líneas y ramas) | `pytest-cov` (`--cov-branch`) | `@vitest/coverage-v8` |
| Quality Gate (80%) | `--cov=logica --cov=servicios --cov-branch --cov-fail-under=80` | `thresholds: { lines: 80, branches: 80 }` en `vite.config.js` |

### 3. Umbral de Cobertura (Coverage) y Exclusiones
- **Umbral:** **80%** en líneas y ramas. Se incorporó `--cov-branch` en `backend/Dockerfile` para que el gate de Docker/CI exija efectivamente 80% de ramas además de líneas.
- **Qué queda fuera:** En backend, `main.py`, `database.py`, `models.py` y `schemas.py` (adaptadores HTTP/ORM sin lógica de dominio pura). En frontend, `app.js` (manipulación directa del DOM, cubierta luego por E2E en TP7).

### 4. Coverage alto no garantiza calidad
```python
def test_trampa():
    calcular_vencimiento("alta")  # sin assert
```
Ejecuta el 100% de las líneas de esa rama sin verificar el resultado. Por eso el coverage detecta código no ejercitado, pero la calidad depende de aserciones concretas (Arrange-Act-Assert).

### 5. Refactorización para Mockear
- **Backend:** `ServicioDeTareas.__init__(self, notificador: INotificador)` recibe el notificador por constructor, permitiendo inyectar `Mock()` y verificar `notificador_mock.enviar.assert_called_once_with(...)`.
- **Frontend:** `pendientesDe(prioridad, traer)` recibe `traer` por parámetro, permitiendo inyectar `vi.fn()` sin necesitar un backend levantado.

### 6. Camino sin cubrir y casos de título válido
- En `logica.py` línea 5 (`if ahora is None:`): los tests inyectan `ahora` explícitamente para garantizar determinismo, dejando la rama `True` sin ejercitar en unit tests (en producción `main.py` la llama sin ese parámetro).
- Se agregaron tests de título válido tanto en `backend/tests/test_logica.py` (`test_validar_titulo_valido_es_aceptado`) como en `frontend/src/lib/tareas.test.js` (`acepta un título válido dentro del límite`) para cubrir las ramas de retorno exitoso.

### 7. Pull Requests y Corrida Verde de Demostración
- **Corrida verde con reporte y artefactos de coverage:** https://github.com/Genacanas/ingsoft3-tp01/actions/runs/35616872359
- **Corrida roja por coverage (gate frenando rama sin tests):** https://github.com/Genacanas/ingsoft3-tp01/actions/runs/35616042887/job/106386884911?pr=23
- **PR #23 (bloqueado → tests agregados → verde → mergeado):** https://github.com/Genacanas/ingsoft3-tp01/pull/23
- **PR #24 (abierto y en rojo demostrando el gate):** https://github.com/Genacanas/ingsoft3-tp01/pull/24

### 8. Problemas encontrados y soluciones
- `pytest` no encontraba `logica` sin el directorio actual en `sys.path`: se usó `python -m pytest`.
- `echo` en PowerShell concatenó una línea en `requirements.txt`: se corrigió con `Set-Content`.
- El `ENTRYPOINT` fijo de `pytest` bloqueaba `coverage report` en CI: se usó `--entrypoint python` en `docker run`.

### 9. Declaración de uso de IA
Se utilizó IA para configurar `vitest` con `@vitest/coverage-v8`, armar la estructura inicial de `logica.py`/`servicios.py` y diagnosticar los pasos de coverage en `ci.yml`. Cada suite fue ejecutada y verificada localmente antes de commitear.

---

## TP06 — CD: Environments, Aprobaciones y Deployment Patterns

### 1. Enlaces del TP06
- **Paquete Backend:** https://github.com/Genacanas/ingsoft3-tp01/pkgs/container/ingsoft3-tp01-backend
- **Paquete Frontend:** https://github.com/Genacanas/ingsoft3-tp01/pkgs/container/ingsoft3-tp01-frontend
- **URLs iniciales en TP6 (recreadas en TP7 como Existing Image):** `https://front-qa-lu45.onrender.com` y `https://front-prod-oqig.onrender.com` → reemplazadas en TP7 por `https://front-qa-vvvs.onrender.com` (QA) y `https://front-prod-tfut.onrender.com` (PROD).
- **Corrida de PR verde (paso de login/publish al registry salteado):** https://github.com/Genacanas/ingsoft3-tp01/actions/runs/36755906081
- **Corrida final en `main` (publicó y desplegó):** https://github.com/Genacanas/ingsoft3-tp01/actions/runs/36766168440

### 2. El artefacto
El pipeline publica las imágenes Docker **únicamente** cuando los tests están en verde y el evento es `push` sobre `main`. Los pasos de publicación están al final de `build-backend` y `build-frontend`; si se publicara cuando fallan los tests, el registry se llenaría de imágenes rotas.

### 3. Continuous Delivery vs Continuous Deployment
Se implementó **Continuous Delivery**: el pipeline automatiza build, verificación y despliegue a QA, pero el paso hacia `production` requiere un **gate humano** (aprobación manual en el environment `production`). Continuous Deployment desplegaría a PROD sin intervención humana.

### 4. El diseño de la cadena
- `needs: deploy-qa` (y luego `integracion` → `e2e` en TP7) garantiza que `deploy-prod` no se ejecute sin pasar QA.
- `if: github.ref == 'refs/heads/main'` en `deploy-qa` asegura que los PRs verifiquen sin desplegar.
- `environment: qa` y `environment: production` aíslan los secrets de los Deploy Hooks de Render por entorno.
- **Imagen del frontend vs variables de entorno:** La imagen del frontend solo contiene los estáticos (`/usr/share/nginx/html`) y `default.conf.template`; las variables `BACKEND_URL` y `DNS_RESOLVER` se inyectan en tiempo de ejecución en cada entorno (QA apunta a `api-qa-h097.onrender.com` y PROD a `api-prod-3ip5.onrender.com`).

### 5. Letra chica del Free Tier, Smoke Test y Garantía de Render
- Los servicios gratuitos de Render entran en suspensión tras 15 minutos sin tráfico (*cold start*). Por eso el smoke test reintenta cada 20 s hasta 30 veces llamando a `/health`, `/api/tareas` y `/`.
- En TP6, Render reconstruía desde el repositorio (por lo que existía riesgo de drift de dependencias respecto a lo testeado en CI). Eso se resolvió en TP7 pasando a **Existing Image** con `imgURL`.

### 6. Estrategia de Deployment, Rollback y Pase Rechazado
- **Estrategia para PROD real:** **Blue-Green**, porque permite validar el entorno nuevo completo y conmutar el tráfico instantáneamente con rollback inmediato, a costa de duplicar infraestructura temporalmente.
- **Rollback en Render:** Invocar los Deploy Hooks de PROD agregando `&ref=<SHA_ANTERIOR>` (cronometrado en 36 s), aclarando que esto revierte código/imagen pero **no** revierte migraciones de esquema en la base de datos.
- **Pase a PROD rechazado (evidencia de gate):** Corrida https://github.com/Genacanas/ingsoft3-tp01/actions/runs/36764457489 — rechazado manualmente por `Genacanas` en el environment `production` por faltar el cambio visual del título en el frontend; luego corregido, verificado en QA y aprobado en la corrida siguiente.

### 7. Declaración de IA
Se utilizó IA para configurar los environments, `ci.yml`, la plantilla Nginx y redactar esta sección, validando cada paso en las corridas de Actions y Render.

---

## TP07 — Contenedores en el Pipeline + Integración y E2E

### 1. Build once, deploy many
Publicar una imagen inmutable en GHCR (`sha-<commit>`) y desplegar esa **misma imagen** en QA y luego en PROD mediante el parámetro `imgURL` del Deploy Hook de Render elimina la recompilación en Render y garantiza que PROD ejecute exactamente los mismos binarios y dependencias verificados en QA.

### 2. Estrategia de etiquetas y trazabilidad
- `sha-<commit>`: inmutable, generada automáticamente en cada `push` a `main`.
- `v7.0.0` (SemVer): etiqueta legible asociada al release (`git rev-list -n1 v7.0.0` → `5aa06e58fbd468df87576cf941f4340dc00b0704`).
- No se usa `latest` porque es mutable y rompe la trazabilidad.
- Para verificar qué imagen corre realmente un entorno, se revisa la pestaña **Events** en Render (`"Triggered via Deploy Hook"` con el tag `sha-...`), ya que un smoke test HTTP 200 podría responder desde el contenedor anterior si un deploy fallara.

### 3. Tests elegidos (Integración y E2E)
- **Integración (`frontend/e2e/api.spec.js` — 3 tests, fixture `request` contra API de QA):**
  1. `GET /api/tareas` devuelve `200` y un array JSON.
  2. `POST /api/tareas` con título válido crea la tarea y devuelve `id`.
  3. `POST /api/tareas` con título vacío devuelve **`400`** (validación explícita del backend con `HTTPException(status_code=400, ...)`).
- **E2E (`frontend/e2e/tareas.spec.js` — 3 tests, browser Chromium contra Frontend de QA):**
  1. Crear una tarea → aparece en la lista → el botón `"Eliminar"` la quita.
  2. Título > 100 caracteres → muestra mensaje de error en el DOM sin crear la tarea.
  3. Crear una tarea → presionar `"Completar"` → el ítem recibe la clase CSS **`completed`** y el botón pasa a **`"Deshacer"`**.

### 4. Diagnóstico por pares (Integración ≠ E2E)

| Integración | E2E | Diagnóstico |
|---|---|---|
| 🟢 | 🟢 | Sistema sano de punta a punta |
| 🟢 | 🔴 | API sana, fallo en frontend o contrato UI (demostrado en PR #34 / commit `6447c165` cambiando `"Agregar Tarea"` por `"Crear Tarea"`) |
| 🔴 | 🔴 | Falla la API o su base de datos; el E2E falla en cascada |
| 🔴 | 🟢 | Improbable (solo si el front usara datos cacheados o mockeados) |

### 5. Integración amplia, Cold Start y Límite de QA compartido
- Se usa **integración amplia** contra la API + PostgreSQL reales de QA (sin mocks locales), mitigando cold starts con el smoke test previo, timeouts de 60 s y `retries: 1` en `playwright.config.js`.
- **Retención de reportes:** Los artefactos Playwright de la corrida roja `38500864916` expiraron al cumplirse los 7 días configurados originalmente; se aumentó `retention-days` a `30` en `.github/workflows/ci.yml` para conservar los reportes descargables por más tiempo.
- **Límite conocido:** Si dos PRs se mergean simultáneamente, ambos despliegan sobre el mismo entorno QA compartido (*race condition* mitigada parcialmente mediante `concurrency` en `deploy-prod`).

### 6. Declaración de IA
Se utilizó IA para diseñar los specs de Playwright, depurar la URL de API en Nginx y redactar esta sección; todas las corridas se validaron en GitHub Actions y Render.

---

## TP08 — Infraestructura como Código (IaC)

### 1. Riel elegido y versiones fijadas
- **Herramienta:** Terraform (`>= 1.5`, ejecutado con `v1.16.6`) contra **Neon** y **Render**.
- **Entorno gestionado:** `preprod` (efímero y desechable, aislado de QA y PROD).
- **Providers fijados:** `kislerdm/neon` (`0.18.0`) y `render-oss/render` (`1.9.1`).

### 2. Problemas encontrados y soluciones
1. **`org_id is required` en Neon (`HTTP 400`):** Se consultó `GET /api/v2/users/me/organizations` con `NEON_API_KEY` para obtener `org-blue-king-13087925` y declararlo en `neon_project.preprod`.
2. **`invalid ownerID` en Render:** Se consultó `/v1/owners` con `RENDER_API_KEY` para identificar el team owner `tea-daul43gu01pc7385am4g`.
3. **Preservación de cuota (750 h/mes Free Tier):** `preprod` se destruye con `terraform destroy` al terminar las pruebas (`resources = 0` en estado local) y se recrea idénticamente con `terraform apply` cuando se necesita demostrarlo.

### 3. Declaración de IA
Se utilizó IA para redactar `infra/main.tf`, `variables.tf` y `outputs.tf` y diagnosticar los errores de `org_id` y `ownerID`, verificando `plan`, `apply`, idempotencia, detección de *drift* y `destroy` contra las APIs reales.

---

## TP09 — DevSecOps, Observabilidad y Continuous Feedback

### 1. Seguridad Shift-Left (Secretos, Dependencias y SAST)
- **Secretos:** Secret Scanning + Push Protection habilitados en GitHub; credenciales de BD y APIs fuera del repositorio (`.env` ignorado, GitHub Secrets por environment).
- **Dependencias (Dependabot):** Se mergeó el PR #53 (`chore(deps): bump fastapi from 0.141.1 to 0.146.0 in /backend`), un *minor bump* retrocompatible validado por toda la cadena de CI (unitarios con >80% coverage, builds Docker, integración y E2E), mientras el CI frenó saltos mayores incompatibles como Vitest 3 → 5.
- **SAST (CodeQL):** Se agregaron `permissions: { contents: read }` explícitos a los jobs `deploy-qa`, `integracion`, `e2e` y `deploy-prod` en `.github/workflows/ci.yml` para evitar alertas de permisos excesivos en workflows, y se habilita **CodeQL Default setup** desde *Settings → Advanced Security* en GitHub.

### 2. Observabilidad: Monitor externo y telemetría en PROD
- **UptimeRobot:** Monitor HTTP(s) sobre `https://api-prod-3ip5.onrender.com/health` cada 5 minutos. Al suspender `api-prod-3ip5` en Render, detectó **DOWN** en 5 minutos y **UP AGAIN** al reanudarlo; luego se pausó para no consumir las 750 h del free tier.
- **Sentry (APM e Issues):**
  - Operaciones más usadas: `POST /api/tareas` y `GET /api/tareas`.
  - Operación más lenta: `POST /api/tareas` con **P95 = 1.06 s** (seguida por `DELETE /api/tareas` con P95 = 706.53 ms), explicado por la latencia de red hacia PostgreSQL en Neon.
  - **Verificación de errores y limpieza de `/api/falla`:** Tras refrescar los eventos de error (`RuntimeError: Falla de prueba controlada del TP9 para Sentry`) y transacciones recientes en Sentry PROD contra `https://api-prod-3ip5.onrender.com`, se **eliminó** el endpoint temporal `@app.get("/api/falla")` de `backend/main.py` siguiendo TP9 §3.5.
- **Continuous Feedback:** Se creó el Issue #59 en el tablero de GitHub Projects del TP3 (`[Performance] Optimizar tiempo de respuesta P95 de POST /api/tareas (1.06s)`).

### 3. Problemas encontrados y soluciones
1. **HTTP 405 en `/health` con peticiones `HEAD` de UptimeRobot:** Se cambió `@app.get("/health")` por `@app.api_route("/health", methods=["GET", "HEAD"])` en `backend/main.py`.
2. **Alcance de DSN de Sentry (Backend vs Frontend):** El DSN del backend se inyecta por variable de entorno (`SENTRY_DSN`) en Render; en frontend, el loader script en `index.html` usa un DSN público de solo envío que no expone permisos de lectura ni administración.

### 4. Declaración de uso de IA
Se utilizó IA para configurar `.github/dependabot.yml`, instrumentar Sentry en FastAPI y frontend vanilla, resolver el soporte `HEAD` en `/health` y consolidar este documento. Todas las métricas, alertas y tests fueron verificados directamente en ejecución real.
