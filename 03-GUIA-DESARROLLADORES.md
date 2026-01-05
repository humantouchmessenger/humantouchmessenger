# Guía de Inicio para Desarrolladores

Bienvenido al equipo de ingeniería de **HumanTouch**. Sigue estos pasos para configurar tu entorno de desarrollo local.

## 1. Prerrequisitos
*   **Docker Desktop** (Debe estar corriendo en modo Linux containers).
*   **.NET 8 SDK**.
*   **Node.js (LTS)** y npm/yarn.
*   **PowerShell 7** (Recomendado para ejecutar los scripts de automatización).

## 2. Configuración Inicial

### Clonar y Variables de Entorno
1.  Clona el repositorio.
2.  Ve a la carpeta `HumanTouch.Database`.
3.  Copia `.env.example` a `.env` y configura las credenciales locales (DB, RabbitMQ, API Keys de IA).

### Infraestructura (Docker)
El proyecto utiliza Docker Compose para levantar la infraestructura base (PostgreSQL, RabbitMQ, Redis).
No intentamos correr todos los microservicios en Docker para desarrollo (para facilitar el debugging), pero sí la infraestructura.

Ejecuta el script de ayuda:
```powershell
./HumanTouch.Database/start-infrastructure.ps1
```
*Esto levantará los contenedores de base de datos y message broker.*

## 3. Ejecución de Microservicios
La solución está dividida en múltiples SLN. Para desarrollar una feature "end-to-end", generalmente necesitas correr:
1.  **Identity Service:** Para loguearte.
2.  **Api Gateway:** Para enrutar peticiones.
3.  **Scheduling Service:** Si trabajas en creación de mensajes.
4.  **Dispatch Engine:** Si trabajas en el envío.

Recomendamos abrir `HT.Dispatch.Engine.sln` o la solución específica que estés tocando en Visual Studio / VS Code y correrla con `F5`.

## 4. Estructura de Proyecto
*   `/src`: Código fuente de cada servicio.
*   `HT.Common.Contracts`: **IMPORTANTE.** Si cambias un DTO o un Evento aquí, debes recompilar este proyecto y actualizar las referencias en los demás servicios. Es el "lenguaje común" del sistema.

## 5. Convenciones de Código
*   **Idioma:** Código en Inglés (nombres de variables, métodos). Comentarios pueden ser en Español si explican lógica compleja.
*   **Commits:** Usamos Conventional Commits (ej. `feat: add whatsapp support`, `fix: timezone error`).
*   **Ramas:** `main` es producción. Feature branches deben salir de `develop` (si existe) o `main` siguiendo el patrón `feature/nombre-feature`.

## 6. Frontend
*   **Web:** Ir a `HT.Frontend.Web`, ejecutar `npm install` y luego `npm run dev`.
*   **App:** Ir a `HT.Frontend.App`, ejecutar `npm install` y luego `npx expo start`.
