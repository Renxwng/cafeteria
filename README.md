# CafeOps — Plataforma E-Commerce & Gestión Operativa de Cafetería

Sistema web integral para la venta, personalización y gestión operativa de una cafetería, diseñado bajo principios de **Ingeniería de Software**, arquitectura escalable, analítica de datos operativos y automatización CI/CD.

---

## Objetivo del Proyecto
Desarrollar una solución *end-to-end* que digitalice el flujo comercial y operativo de una cafetería (cafés de especialidad, panadería y pastelería), permitiendo a los clientes personalizar pedidos en tiempo real, a la cocina gestionar la preparación mediante un tablero operativo (KDS) y a la administración tomar decisiones basadas en métricas de venta, inventario y horas punta.

---

## Arquitectura y Stack Tecnológico
El sistema sigue una arquitectura **Cliente-Servidor desacoplada** con control de acceso basado en roles (**RBAC**):

* **Frontend:** React + TypeScript + Tailwind CSS (Desplegado en Vercel)
* **Backend API:** Node.js (NestJS / Express) o Python (FastAPI) (Desplegado en Render)
* **Base de Datos:** PostgreSQL (Supabase / Neon) con integridad referencial y registro histórico
* **Seguridad:** Autenticación JWT, Hash de contraseñas (Argon2/bcrypt), validación de esquemas (Zod/Pydantic)
* **DevOps & CI/CD:** GitHub Actions (Linting, Testing, Security Audit y Auto-Deploy)

---

## Roles y Módulos del Sistema (RBAC)
1. **Cliente (`ROLE_CLIENT`):**
   * Exploración de catálogo (cafés, panes, queques) y personalización (tamaño, tipo de leche, extras).
   * Selección de modalidad (retiro en local con franja horaria / despacho).
   * Carrito persistente, *checkout* con pasarela de pruebas y seguimiento de estado del pedido.
2. **Barista / Cocina (`ROLE_BARISTA`):**
   * *Kitchen Display System (KDS)* en tiempo real con cola de pedidos pagados.
   * Actualización de estados (`Recibido` → `En preparación` → `Listo` → `Entregado`) y alertas de demora.
3. **Administrador (`ROLE_ADMIN`):**
   * Gestión CRUD de productos, precios, modificadores y control de inventario crítico.
   * **Dashboard Analítico:** Ticket promedio, productos estrella, quiebres de stock y mapa de calor de demanda horaria.

---

## Estándares de Ingeniería Aplicados (ISO / IEEE)
* **ISO/IEC/IEEE 29148 (Requisitos):** Especificación formal de historias de usuario, criterios de aceptación y matriz de trazabilidad.
* **ISO/IEC 25010 (Calidad de Software):** Enfoque en *Usabilidad* (flujo de compra intuitivo y diseño responsivo), *Fiabilidad* (transacciones atómicas en pedidos) y *Mantenibilidad* (arquitectura modular).
* **ISO/IEC 27001 & OWASP Top 10 (Seguridad):** Control estricto de permisos por rol (RBAC), sanitización de inputs, protección CSRF/XSS y gestión segura de variables de entorno.
* **ISO/IEC 12207 (Ciclo de Vida):** Flujo de trabajo basado en *GitFlow*, revisiones de código y *pipelines* automatizados.

---

## Pipeline CI/CD (GitHub Actions)
Cada `push` o `Pull Request` activa automáticamente:
1. **Code Quality:** Verificación de estilos y tipado estático.
2. **Automated Testing:** Pruebas unitarias de lógica de negocio (cálculo de modificadores y stock) e integración de endpoints.
3. **Security Scan:** Auditoría de dependencias vulnerables.
4. **Continuous Deployment:** Despliegue automático a producción tras aprobar todas las etapas en la rama `main`.

---

## Instalación y Ejecución Local
*(Instrucciones de clonado, `.env.example`, migraciones y levantamiento del servidor)*
