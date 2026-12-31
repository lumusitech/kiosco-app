# KioscoApp

Aplicación profesional de punto de venta y gestión para **kioscos y maxikioscos de Argentina**, construida como un **Core único multi-tenant y modular** que se entrega de dos formas sobre el mismo código base:

- **Nube (SaaS Multi-Tenant):** múltiples comercios aislados por `tenant_id`, con hosting, respaldos, monitoreo y mantenimiento.
- **Instalación local (licencia fija):** el mismo stack contenedorizado (`Docker Compose`) desplegado en el local del cliente.

> Estado actual: **fase de documentación y planificación**. El alcance de la `v1.0` y su plan técnico ya están definidos; la implementación del código comienza a continuación.

## Funcionalidades principales (`v1.0`)

- **Multi-tenant y usuarios:** roles `OWNER`, `MANAGER`, `CASHIER` y `STOCKER`, cambio rápido de operador por PIN de 4 dígitos, auditoría de acciones sensibles y personalización por comercio (logo, colores, ticket y parámetros operativos).
- **Catálogo, stock y precios:** catálogo maestro EAN compartido, productos estándar, packs/bultos, servicios de monto variable y venta fraccionada, importación/exportación CSV/Excel, remarcación masiva, stock mínimo, stock negativo configurable y lista de reposición editable.
- **Vencimientos y ofertas:** control de lotes con descuento FEFO, alertas de vencimiento y baja rotación, wizard de promociones (`2x1`, `3x2`, `%`, precio fijo, hasta agotar stock) y generación de cartelería en PDF (A4/A5) y PNG para redes.
- **POS mobile-first y desktop:** PWA instalable, escaneo por cámara o lector HID, búsqueda instantánea con caché local, botones rápidos, carritos en espera, descuentos con permiso y vista ejecutiva móvil («Pulso y Consejos del Dueño»).
- **Cajas y turnos:** múltiples cajas simultáneas, apertura, ingresos/retiros con motivo, cierre con arqueo asistido o ciego y resumen por medio de pago.
- **Pagos:** efectivo con cálculo de vuelto, pagos mixtos, transferencias/tarjetas externas y Mercado Pago integrado (QR fijo por caja, QR dinámico y Checkout Pro) con confirmación por webhook y polling de respaldo.
- **Tiempo real y comprobantes:** sincronización en vivo entre dispositivos (WebSockets/SSE + Redis Pub/Sub), notificaciones in-app y Web Push (VAPID), comprobantes digitales, PDF, envío por WhatsApp e impresión estándar del navegador.

### Módulos adicionales pagos (evolución `v1.x`)

Activables por comercio mediante `tenant_modules`: facturación electrónica ARCA (`arca_invoicing`), proveedores y compras (`suppliers_purchasing`), cuenta corriente de clientes (`customer_credit`), combos/kits y mayoreo (`kits_and_wholesale`), impresión térmica silenciosa y multi-sucursal (`escpos_and_multibranch`).

## Stack tecnológico

- **Monorepo:** `pnpm` workspaces (`apps/api`, `apps/web`, `packages/shared`).
- **Backend (`apps/api`):** NestJS + TypeScript estricto + PostgreSQL + Drizzle ORM + Redis (Pub/Sub y colas/jobs programados).
- **Frontend (`apps/web`):** Angular 22+ (Standalone, Zoneless, Signals-first, `@angular/pwa`) + Tailwind CSS + IndexedDB.
- **Infraestructura:** Docker Compose para despliegue en nube multi-tenant o local con HTTPS/túnel.

## Documentación

- [CONTEXT.md](CONTEXT.md) — contexto de producto, alcance cerrado de la `v1.0` y límites comerciales.
- [Especificación funcional y no funcional](docs/functional-and-nonfunctional-spec.md) — consolidación del alcance funcional, requisitos no funcionales, decisiones técnicas (Angular 22+ SSR/zoneless, Vitest, Node LTS) y estrategia del seed evolutivo.
- [ROADMAP.md](ROADMAP.md) — evolución prevista (`v1.x` → `v3.0`) y módulos futuros.
- [Plan técnico de implementación v1.0](.agents/plans/kiosco-v1-implementation-plan.md) — arquitectura del monorepo, esquema de datos y fases verticales.
- [AGENTS.md](AGENTS.md) — reglas de flujo de trabajo Git del repositorio.

## Puesta en marcha

Aún no hay código de aplicación en el repositorio. Cuando se incorpore la Fase 0 del plan técnico, esta sección documentará los requisitos previos (Node.js, `pnpm`, Docker y Docker Compose), la instalación de dependencias y el levantamiento del entorno de desarrollo.

### Flujo de contribución

- `main` está protegida: no se permite push directo, force push ni borrado.
- Cada cambio se trabaja en una rama auxiliar (`docs/...`, `feat/...`, `fix/...`, `chore/...`) y se integra mediante Pull Request con **squash merge** desde GitHub.
- La revisión, el merge y la integración local manual en `main` (incluido el borrado de ramas auxiliares locales y remotas) los realiza el responsable del repositorio.

## Requisitos operativos

La arquitectura es una PWA con caché local para agilidad y tolerancia a micro-cortes, pero el comercio necesita una **conexión a internet estable** para HTTPS válido, sincronización, Mercado Pago y módulos fiscales.
