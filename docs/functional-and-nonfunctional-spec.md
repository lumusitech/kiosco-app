# KioscoApp — Especificación Funcional y No Funcional

> Documento de referencia que consolida el alcance funcional de la `v1.0`, sus requisitos no funcionales y las decisiones técnicas acordadas para el desarrollo. Complementa a [CONTEXT.md](../CONTEXT.md), [ROADMAP.md](../ROADMAP.md) y al [plan técnico de implementación](../.agents/plans/kiosco-v1-implementation-plan.md).

---

## 1. Especificación funcional

### 1.1 Visión y modalidades de entrega

Aplicación profesional de punto de venta y gestión para **kioscos y maxikioscos de Argentina**, construida como un **Core único multi-tenant y modular** entregado sobre el mismo código base:

- **Nube (SaaS Multi-Tenant):** múltiples comercios aislados por `tenant_id`, con hosting, respaldos, monitoreo y mantenimiento.
- **Instalación local (licencia fija):** el mismo stack contenerizado (`Docker Compose`) desplegado en el local del cliente con un tenant activo.

El alcance cerrado de la `v1.0` y las reglas comerciales están definidos en [CONTEXT.md](../CONTEXT.md). Las versiones futuras y módulos pagos están definidos en [ROADMAP.md](../ROADMAP.md).

### 1.2 Roles y acceso

| Rol | Uso previsto |
| :--- | :--- |
| `OWNER` | Dueño del comercio: configuración, precios, reportes, personalización y acceso total. |
| `MANAGER` | Encargado: operación, catálogo, stock, cajas y personalización según permisos. |
| `CASHIER` | Cajero: ventas, turnos de caja y cobros. |
| `STOCKER` | Repositor: recepción de mercadería, ajustes de stock y vencimientos. |

- Autenticación completa (login/refresh) y **cambio rápido de operador por PIN numérico de 4 dígitos** sin cerrar la sesión del dispositivo.
- Auditoría de acciones sensibles: anulaciones, descuentos manuales, ajustes de stock, cambios de precio y cierres con diferencia.

### 1.3 Módulos funcionales de la `v1.0`

1. **Multi-tenancy y personalización:** aislamiento estricto por `tenant_id` en base de datos, caché y eventos en tiempo real; branding por tenant (logo, nombre comercial, color primario, encabezado/pie de ticket) y banderas operativas (`allowNegativeStock`, `blindCashClose`, `expiryAlertDays`, `stagnantDaysThreshold`).
2. **Catálogo, stock y precios:** catálogo maestro EAN compartido para autocompletar productos; ítems estándar, packs/bultos con factor de conversión, servicios de monto variable (SUBE, recargas) y venta fraccionada decimal; importación/exportación CSV/Excel; remarcación masiva con margen sobre costo; stock mínimo, stock negativo configurable y lista de reposición editable con exportación (WhatsApp/PDF/CSV).
3. **Vencimientos, estancados y ofertas:** lotes (`product_batches`) con descuento FEFO; detección de lotes próximos a vencer y productos estancados; flujo Toast → Wizard → POS; mecánicas `2x1`, `3x2`, `%`, precio fijo y hasta agotar stock; cartelería PDF A4/A5 y PNG para redes/WhatsApp.
4. **POS mobile-first y desktop:** PWA instalable con atajos de teclado; escaneo por cámara (`BarcodeDetector` con fallback `@zxing/browser`) y lector HID USB/Bluetooth; búsqueda instantánea con caché local; botones rápidos; carritos en espera; descuentos con permiso de rol; botón *"Anotar producto pedido no ofrecido"*.
5. **Cajas y turnos:** múltiples cajas por sucursal; apertura con fondo inicial; ingresos/retiros manuales con motivo obligatorio; cierre con arqueo asistido o ciego, diferencia y resumen por medio de pago.
6. **Pagos y Mercado Pago:** efectivo con vuelto; pagos mixtos; transferencias/tarjetas externas; integración por comercio con POS de Mercado Pago (QR fijo en cartelito, QR dinámico y Checkout Pro) con webhook validado y polling de respaldo.
7. **Tiempo real, notificaciones y comprobantes:** sincronización en vivo entre dispositivos (WebSockets/SSE + Redis Pub/Sub); notificaciones in-app y Web Push (VAPID) por rol/usuario; comprobantes digitales, PDF, envío por WhatsApp e impresión de navegador (58 mm/80 mm/A4).
8. **Vista ejecutiva "Pulso y Consejos del Dueño":** ventas del día en vivo, desglose por medio de pago, ganancia bruta estimada, ticket promedio, estado de cajas y rankings (más vendidos, menos vendidos, más rentables y productos solicitados no ofrecidos).

### 1.4 Módulos adicionales pagos (evolución `v1.x`)

Activables por tenant mediante `tenant_modules`: `arca_invoicing`, `suppliers_purchasing`, `customer_credit`, `kits_and_wholesale` y `escpos_and_multibranch`, con el alcance detallado en [ROADMAP.md](../ROADMAP.md).

### 1.5 Exclusiones explícitas de la `v1.0`

- Controladores fiscales físicos antiguos y lectura serial directa de balanzas.
- Operación permanente 100 % desconectada de internet.
- Impresión térmica silenciosa sin diálogo del navegador.
- El comercio requiere conexión a internet estable para HTTPS válido (cámara, Service Worker, Web Push), sincronización, Mercado Pago y módulos fiscales.

### 1.6 Datos de prueba (cobertura funcional del seed)

El seed es evolutivo: cada fase incorpora los datos necesarios para probar sus flujos y casos borde (ver sección 2.8). En Fase 0 incluye el catálogo maestro EAN realista; en Fase 1 suma tenants, sucursales, cajas y usuarios de todos los roles; en Fase 2 productos por tenant, stock y lotes con vencimientos; en Fase 3 turnos, ventas y movimientos de caja; en Fase 4 pagos y notificaciones; en Fase 5 promociones de todas las mecánicas.

---

## 2. Especificación no funcional

### 2.1 Arquitectura y stack

- **Monorepo:** `pnpm` workspaces con `apps/api`, `apps/web` y `packages/shared` (`@kiosco/shared` con contratos, enums, eventos y esquemas Zod).
- **Backend (`apps/api`):** NestJS + TypeScript estricto + PostgreSQL 16 + Drizzle ORM + Redis 7 (Pub/Sub y colas/jobs).
- **Frontend (`apps/web`):** Angular 22+ con SSR obligatorio desde el inicio, Tailwind CSS, `@angular/pwa` e IndexedDB para caché de catálogo.
- **Infraestructura:** Docker Compose con perfiles/plantillas para despliegue Cloud multi-tenant y Local con HTTPS/túnel.

### 2.2 Frontend Angular 22+

- **Zoneless por defecto:** desde Angular v21+ el modo zoneless es el comportamiento predeterminado. **No** se usa `provideExperimentalZonelessChangeDetection()` (obsoleto), `provideZonelessChangeDetection()` ni `provideZoneChangeDetection()`, y no se incluye `zone.js` en `polyfills` ni en dependencias.
- **SSR obligatorio:** proyecto generado con SSR habilitado (`@angular/ssr`, `AngularNodeAppEngine`, `outputMode: "server"`), hidratación vía `provideClientHydration()` (la hidratación incremental y el event replay ya vienen por defecto en v22; no usar `withIncrementalHydration()`, deprecado desde v22.0). El servidor SSR queda preparado para servir HTML renderizado y derivar `/api` al backend NestJS.
- **Aislamiento de APIs de navegador:** cualquier acceso a `window`, `document`, `localStorage`, IndexedDB, cámara o Service Worker se restringe al cliente con `isPlatformBrowser`, `afterNextRender` o `DOCUMENT` inyectado.
- **Componentes y estado modernos:** standalone implícito (no escribir `standalone: true`), `OnPush` implícito en v22+ (no declarar `changeDetection`), Signals (`signal`, `computed`, `linkedSignal`), `input()`, `output()`, `model()`, control flow nativo (`@if`, `@for`, `@switch`), lazy loading de rutas y `httpResource()` para lecturas HTTP reactivas compatibles con SSR.
- **PWA:** service worker con `@angular/pwa`; caché de catálogo en IndexedDB para búsqueda instantánea y tolerancia a micro-cortes, sin prometer operación offline profunda en `v1.0`.

### 2.3 Backend y contratos

- **TypeScript estricto:** `strict: true` y prohibición de `any` en `api`, `web` y `shared`.
- **Validación:** Zod / `class-validator` en entradas y contratos compartidos desde `@kiosco/shared`.
- **Aislamiento multi-tenant:** todas las tablas operativas incluyen `tenant_id` indexado como primer componente de índices compuestos `(tenant_id, ...)`; `TenantGuard` + interceptor inyectan el contexto autenticado y las transacciones críticas refuerzan el filtrado.
- **Integridad:** descuento de stock, consumo FEFO de lotes y movimientos de caja ocurren en transacciones ACID de PostgreSQL.
- **Desacoplamiento:** puertos y adaptadores para `PaymentGatewayPort`, `FiscalInvoicingPort` y `PrintDriverPort`; eventos de dominio internos en NestJS (`sale.completed`, `inventory.adjusted`, `cash_shift.closed`) para desacoplar módulos futuros.
- **Preparación para el futuro:** IDs UUID generados en aplicación (v4/v7), snapshots históricos en `sale_items` (nombre, precio, costo y alícuota), `receipt_review_token` reservado en `sales` desde `v1.0`.

### 2.4 Seguridad y privacidad

- Contraseñas y PINs con hash seguro; tokens de sesión con expiración y refresh controlado.
- Cifrado de credenciales sensibles (tokens de Mercado Pago, certificados ARCA).
- Validación de firma HMAC en webhooks y cierre idempotente de pagos (sin doble acreditación).
- Auditoría persistente de acciones sensibles; rate limiting, CORS y headers de seguridad revisados antes de `v1.0`.
- Protección del seed para que no se ejecute en producción sin habilitación explícita.

### 2.5 Versiones y compatibilidad

- **Node.js:** última línea LTS (hoy 26.x; fallback a 24.x si alguna herramienta no la soporta), fijada con `.nvmrc` y `engines`.
- **Dependencias:** últimas versiones estables/LTS compatibles entre sí; antes de instalar se verifica la documentación vigente con `context7`. Cualquier excepción por incompatibilidad se documenta.
- **Versionado semántico estricto:** `PATCH` (bugs/seguridad), `MINOR` (módulos opcionales) y `MAJOR` (saltos de plataforma).

### 2.6 Calidad y testing

- **Vitest** como runner único en `api`, `shared` y `web`.
- `lint`, `typecheck`, `test` y `build` obligatorios en verde en todos los paquetes.
- Tests unitarios e integración de reglas críticas (aislamiento tenant, stock/FEFO, motor de promociones, firma de webhooks, arqueo de caja) y pruebas E2E de flujos completos con Playwright.
- Verificación manual con el seed de datos para recorrer rutas, comportamientos y errores.

### 2.7 Datos y seed evolutivo

- **Catálogo maestro EAN (`master_ean_catalog`)** desde Fase 0, con columnas preparadas para el futuro: identificación (`barcode`, `name`, `brand`, `category_name`, `source`, `verified`), detalles intrínsecos (`description`, `unit_of_measure`, `net_content`, `default_shelf_life_days`, `default_tax_rate`, `is_variable_service`, `image_url`) y `updated_at`.
- **Seed enriquecido desde Fase 0:** ~200–300 productos realistas de kiosco argentino con todos los campos poblados.
- **Fixtures versionados** con el esquema completo que consumirán las fases siguientes: costos, precios, margen, stock inicial y mínimo, packs, productos decimales y sin código de barras, botones rápidos, alícuota, `last_sold_at` variable y vida útil para generar vencimientos.
- **Vencimientos relativos:** en Fase 2 las fechas de los lotes se calculan respecto de `SEED_REFERENCE_DATE` (por defecto, la fecha de ejecución) para disponer de lotes por vencer (dentro de 21 días), lejanos, vencidos y consumidos.
- **Ejecución:** `pnpm db:seed` y `pnpm db:seed:reset`; runner ordenado por dominios, determinista, idempotente (upsert por clave natural), con test de idempotencia y protección en producción.

### 2.8 Infraestructura y operación

- **Docker Compose:** PostgreSQL 16 y Redis 7 con healthchecks y volúmenes persistentes (perfiles dev/prod y plantillas Cloud/Local).
- **Despliegue Local:** HTTPS mediante túnel o certificado local; backup automático con `pg_dump`.
- **Despliegue Cloud:** onboarding de tenants, monitoreo y respaldos.
- **Health check:** `GET /api/health` verifica PostgreSQL y Redis en tiempo real.
- **PWA:** auditoría Lighthouse de instalabilidad Android/iOS/Desktop antes de `v1.0`.

### 2.9 Criterios de aceptación de Fase 0

1. `pnpm install` sin errores y lockfile versionado.
2. `pnpm typecheck`, `pnpm lint`, `pnpm test` y `pnpm build` en verde en todos los paquetes, incluyendo build de servidor y cliente de Angular con SSR.
3. `docker compose up -d` levanta PostgreSQL y Redis sanos.
4. `GET /api/health` responde OK con ambos servicios disponibles y error controlado si alguno falla.
5. La app Angular sirve HTML renderizado por SSR en desarrollo y producción, sin `zone.js` ni providers de change detection.
6. `pnpm db:seed` carga el catálogo maestro EAN de forma idempotente y `pnpm db:seed` repetido no duplica registros.
