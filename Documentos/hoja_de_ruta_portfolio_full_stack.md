# Hoja de Ruta: Portfolio Full-Stack

> **Regla de oro:** Cada fase debe terminar con una versión desplegada y funcional en producción. Así tendrás un portfolio utilizable desde las primeras semanas y tu historial de GitHub reflejará una evolución profesional real.

---

## Fase 1: MVP Funcional y Contenedorizado (Semanas 1–2)
**Objetivo:** Tener la web online, rápida y con una base sólida, sin añadir complejidad innecesaria.

- [ ] **Frontend base:** Landing page, sección de proyectos, perfil profesional y formulario de contacto. Diseño *responsive* y soporte para tema claro/oscuro.
- [ ] **Backend mínimo:** API REST con endpoints para listar proyectos y recibir mensajes del formulario, con validación estricta de datos.
- [ ] **Persistencia:** Base de datos (PostgreSQL/MariaDB o MongoDB) con migraciones o esquema inicial versionado.
- [ ] **Docker:** `Dockerfile` optimizados (*multi-stage builds*) para frontend y backend, más un `docker-compose.yml` para levantar todo en local con un solo comando.
- [ ] **Primer despliegue:** Subir el proyecto a un servidor (VPS o nube) detrás de un proxy inverso (Nginx o Caddy) con HTTPS automático.

---

## Fase 2: CI/CD y Calidad de Código (Semana 3)
**Objetivo:** Eliminar despliegues manuales y asegurar que nada se rompa al añadir nuevas funciones.

- [ ] **Higiene de código:** Configurar linters, formateadores y *pre-commit hooks* (Husky / lint-staged) para mantener un estilo consistente.
- [ ] **Testing base:** Tests unitarios para la lógica principal y tests de integración para los endpoints de la API usando una base de datos efímera.
- [ ] **Pipeline de GitHub Actions:** Automatizar el flujo en cada Pull Request (*lint* → *tests* → *build*) y el despliegue automático (*Continuous Deployment*) al hacer *merge* a `main`.
- [ ] **Healthcheck:** Endpoint `/health` que compruebe la conectividad real con la base de datos.

---

## Fase 3: Dinamismo, Rendimiento y Seguridad (Semanas 4–5)
**Objetivo:** Demostrar control de una aplicación *full-stack* completa en producción.

- [ ] **Panel de administración (`/admin`):** Autenticación segura (JWT u OAuth2) para añadir o editar proyectos y revisar mensajes sin tocar el código.
- [ ] **Documentación pública:** Swagger / OpenAPI accesible en `/api/docs`.
- [ ] **Redis:** Capa de caché para datos externos (como tus repositorios de GitHub) y *rate limiting* para proteger el login y el formulario de contacto.
- [ ] **Tests E2E:** Pruebas de extremo a extremo (Playwright o Cypress) para los flujos críticos.
- [ ] **Internacionalización (i18n):** Soporte bilingüe (ES/EN) con cambio dinámico.

---

## Fase 4: Observabilidad e Infraestructura como Código (Semana 6)
**Objetivo:** Elevar el proyecto a estándares de ingeniería DevOps y Cloud.

- [ ] **Logs y métricas:** Logs estructurados en JSON y monitorización de errores/latencia (Sentry, Uptime Kuma o Prometheus + Grafana).
- [ ] **Seguridad en el pipeline:** Escaneo automático de vulnerabilidades en dependencias e imágenes Docker (Trivy y Dependabot).
- [ ] **IaC:** Definir los recursos de red, servidor o nube mediante Terraform u OpenTofu para que la infraestructura sea reproducible.

---

## Fase 5: Diferenciadores "Wow" y Tiempo Real (Semanas 7+)
**Objetivo:** Hacer que cualquier perfil técnico que visite tu web recuerde tu candidatura.

- [ ] **Página `/architecture`:** Explicación visual de cómo funciona el portfolio, decisiones técnicas tomadas y enlaces directos al repositorio y al pipeline.
- [ ] **Tiempo real:** Dashboard en vivo con WebSockets o SSE mostrando el estado de los servicios, latencia de la API y fecha del último despliegue.
- [ ] **IA y automatización:** Integrar un asistente conversacional (RAG) entrenado con tu CV y proyectos, o conectar el formulario de contacto a un flujo automatizado (por ejemplo, con n8n) que envíe notificaciones inmediatas a Telegram o Discord.

---

## Buenas prácticas transversales
- [ ] Trabajar con ramas por funcionalidad (`feature/...`).
- [ ] Utilizar *Conventional Commits* (`feat:`, `fix:`, `chore:`, `ci:`, etc.).
- [ ] Abrir Pull Requests hacia `main` y esperar a que pasen todos los checks de CI antes de hacer *merge*.