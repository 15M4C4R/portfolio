# Stack Tecnológico: Portfolio Full-Stack

Este documento define las tecnologías seleccionadas bajo la estrategia **80/20** (80% base consolidada de tu perfil y 20% herramientas nuevas de alto valor en el mercado) y el rol concreto de cada una en el proyecto.

---

## 1. Frontend
* **React + Vite:** Base de la interfaz de usuario. Permite desarrollar una aplicación rápida, modular y con tiempos de compilación mínimos.
* **TypeScript:** Tipado estricto en toda la aplicación para evitar errores en tiempo de ejecución y compartir contratos de datos (interfaces/tipos) con el backend.
* **Tailwind CSS:** Estilizado rápido, consistente y *mobile-first*, facilitando la implementación del tema claro/oscuro.
* **i18next (o react-i18next):** Soporte multiidioma (Español / Inglés) con cambio dinámico sin recargar la página.

## 2. Backend
* **Node.js + Express (con TypeScript):** Núcleo de la API RESTful principal. Se encarga de servir los proyectos, gestionar el formulario de contacto, la autenticación del panel privado y la lógica de negocio.
* **Swagger / OpenAPI:** Generación de documentación interactiva en `/api/docs` para que cualquier evaluador técnico pueda explorar y probar los endpoints.
* **Socket.IO (o SSE):** Comunicación en tiempo real para el dashboard de estado en vivo (visitantes activos, latencia de la API o estado de los servicios).
* **Python (Microservicio opcional en Fase 5):** Para aislar tareas de IA (asistente RAG sobre tu CV) o automatizaciones específicas aprovechando el ecosistema Python.

## 3. Datos y Caché
* **MariaDB:** Base de datos relacional principal para almacenar de forma estructurada los proyectos, mensajes de contacto, usuarios administradores y métricas propias.
* **Prisma (u ORM similar):** Gestión de esquemas, consultas tipadas y migraciones de base de datos versionadas en Git.
* **Redis:**
  * **Caché:** Almacenar temporalmente respuestas de APIs externas (como tus repositorios de GitHub) para mejorar la velocidad y evitar límites de peticiones.
  * **Rate Limiting:** Proteger endpoints públicos (login y formulario de contacto) frente a spam o fuerza bruta.

## 4. Testing y Calidad de Código
* **ESLint + Prettier:** Análisis estático y formateo automático para mantener un código limpio y uniforme.
* **Husky + lint-staged:** *Pre-commit hooks* que impiden subir código con errores de formato o *linting*.
* **Vitest / Jest:** Tests unitarios y de integración para validar la lógica de negocio y los endpoints de la API.
* **Playwright:** Pruebas End-to-End (E2E) automatizadas para verificar flujos críticos en un navegador real (navegación, cambio de idioma, envío de formulario).

## 5. Contenedores, CI/CD e Infraestructura
* **Docker & Docker Compose:** Contenedorización de frontend, backend, base de datos y Redis mediante *multi-stage builds* para garantizar que el entorno local y el de producción sean idénticos.
* **GitHub Actions:** Pipeline automatizado de CI/CD que ejecuta *linting*, tests, escaneo de seguridad, construcción de imágenes Docker y despliegue automático a producción tras hacer *merge* a `main`.
* **Nginx / Caddy:** Proxy inverso encargado de enrutar el tráfico, aplicar compresión y gestionar certificados SSL/HTTPS automáticos (Let's Encrypt).
* **Terraform / OpenTofu (Fase 4):** Infraestructura como Código (IaC) para provisionar y versionar los recursos del servidor o nube de forma reproducible.

## 6. Observabilidad y Seguridad
* **Pino / Winston:** Generación de logs estructurados en formato JSON para facilitar la depuración en producción.
* **Sentry / Uptime Kuma:** Monitorización de errores en tiempo real, disponibilidad del servicio y alertas de caída.
* **Trivy + Dependabot:** Escaneo automático de vulnerabilidades en dependencias e imágenes Docker dentro del pipeline de CI/CD.

## 7. Automatización e IA (Fase 5)
* **n8n:** Orquestación de flujos automáticos (por ejemplo, recibir un mensaje del formulario de contacto y enviar una notificación inmediata a Telegram/Discord).
* **Dify / RAG:** Asistente conversacional integrado en la web alimentado con tu CV y proyectos para responder preguntas técnicas de reclutadores.