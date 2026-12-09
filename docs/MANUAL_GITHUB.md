# Manual de usuario de GitHub – Proyecto Mikhuy

Este manual explica cómo está organizado el repositorio de **Mikhuy** y cómo trabajar con él en GitHub: ramas, Pull Requests, Issues, tablero de proyecto y automatización con GitHub Actions.

- **Repositorio:** https://github.com/jhoshuet24-web/Mikhuy
- **Aplicación (frontend):** https://mikhuy-blush.vercel.app
- **API (backend):** https://mikhuy-anu8.onrender.com/api/health

---

## 1. Estructura del repositorio

```
Mikhuy/
├── .github/
│   └── workflows/
│       ├── ci-backend.yml    CI del backend (compila y prueba)
│       ├── ci-frontend.yml   CI del frontend (build y pruebas)
│       └── cd.yml            CD: despliega a Render y Vercel
├── backend/                  API REST (Spring Boot, Java 17, Maven) y Dockerfile
├── front/                    Aplicación Angular 22 y vercel.json
├── docs/
│   └── MANUAL_GITHUB.md      Este manual (ruta de gestión de GitHub)
├── DESPLIEGUE.md             Instrucciones de despliegue
└── .gitignore
```

GitHub solo ejecuta los workflows ubicados en `.github/workflows/` en la raíz del repositorio.

## 2. Ramas

| Rama | Uso |
|---|---|
| `main` | Producción. Solo recibe cambios mediante Pull Request. Cada push a `main` dispara el CD. |
| `develop` | Integración. Aquí se juntan los cambios de desarrollo. |
| `feature/…`, `bugfix/…`, `hotfix/…` | Ramas de trabajo para una funcionalidad, una corrección o una urgencia. |

## 3. Recorrido por las pestañas del repositorio

| Pestaña | Qué muestra | Para qué sirve |
|---|---|---|
| **Code** | Archivos y carpetas de la rama, último commit, número de ramas y commits, botón *Code* para clonar. | Explorar el código y clonar el proyecto. |
| **Commits** | Historial de cambios con autor, fecha, SHA y estado de los controles (✓). | Auditar quién cambió qué y rastrear un cambio hasta su Pull Request. |
| **Branches** | Rama por defecto y ramas de trabajo, con *Behind/Ahead* y su Pull Request. | Administrar el flujo de ramas. |
| **Issues** | Tareas con responsable, etiquetas (`priority:` y `type:`), milestone y checklist. | Registrar y asignar el trabajo. Un commit puede cerrar un Issue con `Fixes #ID` o `Closes #ID`. |
| **Pull requests** | Cambios propuestos para integrarse. Filtros *Open* y *Closed*; pestaña *Checks* con el resultado del CI. | Revisar el código y fusionar (*Merge*) cuando el CI está en verde. |
| **Actions** | Workflows (CD Producción, CI Backend, CI Frontend) y sus ejecuciones con jobs, pasos y logs. | Comprobar que el CI pasa y que el despliegue se realiza; diagnosticar fallos. |
| **Projects** | Tablero Kanban (Backlog, To Do, In Progress, Code Review / QA, Done) y vista de tabla. | Planificar los Sprints y ver el avance. |
| **Settings** | Configuración del repositorio, incluido *Secrets and variables → Actions*. | Guardar credenciales de forma segura. |

## 4. Flujo de trabajo (GitHub Flow)

1. Actualizar la rama de desarrollo:
   ```bash
   git checkout develop
   git pull
   ```
2. Crear una rama descriptiva:
   ```bash
   git checkout -b feature/nombre-de-la-funcionalidad
   ```
3. Hacer los cambios y registrarlos:
   ```bash
   git add .
   git commit -m "feat: descripción corta del cambio"
   ```
4. Subir la rama:
   ```bash
   git push -u origin feature/nombre-de-la-funcionalidad
   ```
5. En GitHub: **Pull requests → New pull request**. Base `main` (o `develop`) y compare con tu rama.
6. Esperar que **CI Backend** y/o **CI Frontend** salgan en verde (pestaña *Checks*).
7. Hacer **Merge**. El push resultante a `main` ejecuta **CD Producción**.
8. Verificar en **Actions** que los dos jobs terminan en verde y abrir la aplicación.

> Recomendación: vincular cada cambio con su Issue en el mensaje del commit o en la descripción del Pull Request (`Closes #6`).

## 5. Automatización con GitHub Actions

| Workflow | Archivo | Se ejecuta cuando | Qué hace |
|---|---|---|---|
| CI Backend | `ci-backend.yml` | Push a `develop` o Pull Request hacia `main`, con cambios en `backend/` | Levanta MySQL de prueba, compila y ejecuta las pruebas con Maven. |
| CI Frontend | `ci-frontend.yml` | Push a `develop` o Pull Request hacia `main`, con cambios en `front/` | Instala dependencias, construye Angular y ejecuta las pruebas. |
| CD Producción | `cd.yml` | Push a `main` (merge) o ejecución manual | Despliega el backend en Render y el frontend en Vercel. |

### Jobs del CD (`cd.yml`)

**CD Backend to Render**
1. Clonar repositorio.
2. Instalar JDK 17.
3. Verificar que el backend compila (`mvn -B -DskipTests package`).
4. Disparar el despliegue en Render con su *Deploy Hook* (`curl -X POST`).

**CD Frontend to Vercel**
1. Clonar repositorio.
2. Instalar Node 22 y el CLI de Vercel.
3. `vercel pull`, `vercel build --prod` y `vercel deploy --prebuilt --prod`.

### Ejecutar el CD manualmente
**Actions → CD Producción → Run workflow → rama `main` → Run workflow**.

## 6. Secretos del repositorio

Se guardan en **Settings → Secrets and variables → Actions → New repository secret**. Nunca se escriben en el código.

| Secreto | Origen |
|---|---|
| `RENDER_DEPLOY_HOOK_URL` | Render → servicio → Settings → Deploy Hook |
| `VERCEL_TOKEN` | Vercel → cuenta → Settings → Tokens |
| `VERCEL_ORG_ID` | Vercel → ID del equipo o cuenta |
| `VERCEL_PROJECT_ID` | Vercel → proyecto → Settings → General |

Las variables del backend (`SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`, `APP_JWT_SECRET`, `APP_CORS_ORIGINS`, `APP_BOOTSTRAP_ADMIN_PASSWORD`) se configuran en **Render → Environment**.

## 7. Solución de problemas

| Problema | Qué revisar |
|---|---|
| Un CI sale en rojo | Abrir la ejecución en **Actions**, entrar al job y expandir el paso que falló para leer el log. |
| El CD falla en "Disparar despliegue en Render" | Comprobar que el secreto `RENDER_DEPLOY_HOOK_URL` existe y es válido. |
| El CD falla en "Desplegar en Vercel" | Comprobar `VERCEL_TOKEN`, `VERCEL_ORG_ID` y `VERCEL_PROJECT_ID`. |
| La API tarda en responder | El plan gratuito de Render se suspende sin tráfico; abrir `/api/health` y esperar hasta 50 segundos o más. |
| No aparece *Settings* en el repositorio | Se necesitan permisos de administrador; pedirlos al propietario. |
| El frontend no llega al backend | Verificar `APP_CORS_ORIGINS` en Render e incluir `https://mikhuy-blush.vercel.app`. |

## 8. Buenas prácticas

- Un cambio por Pull Request, con un título claro.
- Revisión por pares en un máximo de 24 horas.
- No subir contraseñas, tokens ni secretos al repositorio.
- Mantener `main` siempre desplegable.
