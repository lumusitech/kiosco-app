# Plan Técnico de Implementación por Fases — KioscoApp v1.0

> Plan de arquitectura e implementación en fases verticales para [CONTEXT.md](file:///home/carludev/Work/kiosco-app/CONTEXT.md). Cada fase deja un incremento compilable, probado y verificable de punta a punta.

---

## 1. Arquitectura del Monorepo

```text
kiosco-app/
├── apps/
│   ├── api/                        # NestJS + Drizzle ORM + PostgreSQL + Redis + WebSockets/SSE
│   │   ├── src/
│   │   │   ├── common/             # Guards (Tenant, Roles, ModuleFlag), decorators, filtros, crypto
│   │   │   ├── database/           # Drizzle schema, migraciones, seeds (EAN maestro inicial)
│   │   │   ├── modules/
│   │   │   │   ├── auth/           # JWT, refresh tokens, PIN rápido de operador
│   │   │   │   ├── tenants/        # Configuración, branding, feature flags (tenant_modules)
│   │   │   │   ├── catalog/        # Productos, categorías, EAN maestro, CSV/Excel, precios masivos
│   │   │   │   ├── inventory/      # Stock, movimientos, lotes/vencimientos (FEFO), baja rotación
│   │   │   │   ├── promotions/     # Ofertas (2x1, %, fijo, hasta agotar stock) + PDF/PNG flyers
│   │   │   │   ├── pos/            # Ventas, ítems variables, carritos en espera, comprobantes
│   │   │   │   ├── cash-registers/ # Cajas, turnos, apertura/cierre, sangrías, arqueo
│   │   │   │   ├── payments/       # Efectivo, mixtos, Mercado Pago (POS QR, dinámico, Checkout Pro)
│   │   │   │   ├── realtime/       # Gateway WebSocket/SSE + Redis Pub/Sub por tenant
│   │   │   │   ├── notifications/  # Bandeja in-app, Web Push (VAPID), cron vencimientos/estancados
│   │   │   │   └── reports/        # Vista Pulso del Dueño, métricas en vivo, auditoría
│   └── web/                        # Angular 22+ (Zoneless, Signals, @angular/pwa, Tailwind CSS)
│       └── src/app/
│           ├── core/               # Auth/PIN state, TenantThemeService, ApiClient, RealtimeService, SwPush, IndexedDB
│           ├── shared/             # UI móvil táctil, scanner cámara/HID, componentes de impresión/toast
│           └── features/           # Módulos verticales: auth, pos, catalog, inventory, promos, cash, dashboard, settings
├── packages/
│   └── shared/                     # Contratos TypeScript compartidos (DTOs, enums, eventos WS, esquemas Zod)
├── docker/                         # Dockerfiles (api, web/nginx) y docker-compose (cloud & local)
├── CONTEXT.md
└── .agents/plans/kiosco-v1-implementation-plan.md
```

### Decisiones Técnicas Transversales
- **TypeScript estricto:** `strict: true`, cero uso de `any` en `api`, `web` y `shared`; validación de entrada con `Zod` / `class-validator` y tipos compartidos desde `@kiosco/shared`.
- **Aislamiento Multi-Tenant:** todas las tablas operativas incluyen `tenant_id` indexado como primer componente de índices compuestos `(tenant_id, ...)`. Un `TenantGuard` + interceptor inyectan el contexto de tenant autenticado, y en transacciones críticas se refuerza con filtrado obligatorio.
- **Integridad de stock y caja:** todo descuento de stock (`UPDATE products SET stock = stock - qty`), consumo de lotes FEFO y registro de movimientos de caja ocurre dentro de transacciones ACID de PostgreSQL (`db.transaction`).
- **Angular 22+ Moderno:** SSR obligatorio desde el inicio (`@angular/ssr`, `provideClientHydration()`, `outputMode: "server"`), PWA (`@angular/pwa`) y Tailwind CSS. El modo **zoneless es el comportamiento por defecto desde v21+**: no se usa `provideExperimentalZonelessChangeDetection()` ni `provideZonelessChangeDetection()` ni `provideZoneChangeDetection()`, y no se incluye `zone.js`. Estado reactivo con `signal()` / `computed()` / `linkedSignal()`, `httpResource()` para lecturas HTTP, control flow nativo (`@if`, `@for`, `@switch`), inputs/outputs por señal, standalone y `OnPush` implícitos, APIs de navegador aisladas con `isPlatformBrowser`/`afterNextRender`, y caché de catálogo en IndexedDB para búsquedas instantáneas en mostrador.
- **Versiones:** Node.js en su última línea LTS (fijada con `.nvmrc`/`engines`; fallback a la LTS anterior solo ante incompatibilidad comprobada) y resto de dependencias en última versión estable/LTS compatible.
- **Testing:** Vitest como runner único en `api`, `shared` y `web`.
- **Documentación oficial:** antes de implementar integraciones críticas (Angular 22, Drizzle, Mercado Pago v2 SDK, `web-push`, generación PDF/Canvas), consultar la documentación vigente mediante `context7`.

---

## 2. Esquema de Datos Base (PostgreSQL + Drizzle ORM)

### Núcleo Multi-Tenant y Seguridad
- `tenants`: `id`, `slug`, `name`, `logo_url`, `primary_color`, `ticket_footer`, `settings_json` (`allowNegativeStock`, `blindCashClose`, `expiryAlertDays`, `stagnantDaysThreshold`), `deployment_mode`, `created_at`.
- `tenant_modules`: `id`, `tenant_id`, `module_code`, `enabled`, `activated_at`, `expires_at` (`UNIQUE(tenant_id, module_code)`).
- `branches`: `id`, `tenant_id`, `name`, `address`, `is_default`.
- `users`: `id`, `tenant_id`, `branch_id`, `email`, `password_hash`, `full_name`, `role` (`OWNER | MANAGER | CASHIER | STOCKER`), `quick_pin_hash`, `is_active`.
- `audit_logs`: `id`, `tenant_id`, `user_id`, `action`, `entity_type`, `entity_id`, `metadata_json`, `created_at`.

### Catálogo, Inventario y Vencimientos
- `master_ean_catalog` *(global compartido, creado en Fase 0)*: `barcode` (PK), `name`, `brand`, `category_name`, `description`, `unit_of_measure` (`UNIT | KG | L | ML | G`), `net_content`, `default_shelf_life_days`, `default_tax_rate`, `is_variable_service`, `image_url`, `source`, `verified`, `updated_at`.
- `categories`: `id`, `tenant_id`, `name`, `color`, `sort_order`.
- `products`: `id`, `tenant_id`, `barcode`, `sku`, `name`, `category_id`, `item_type` (`STANDARD | PACK | VARIABLE_SERVICE`), `base_product_id` *(nullable para packs)*, `pack_quantity`, `cost_price`, `sale_price`, `stock_qty`, `min_stock_qty`, `allow_decimal_qty`, `is_quick_button`, `last_sold_at`, `is_active`.
- `product_batches`: `id`, `tenant_id`, `product_id`, `batch_code`, `initial_qty`, `remaining_qty`, `expires_at`, `created_at`. *(Índice en `(tenant_id, expires_at)` para barrido eficiente de vencimientos).*
- `inventory_movements`: `id`, `tenant_id`, `product_id`, `batch_id`, `user_id`, `type` (`SALE | RESTOCK | ADJUSTMENT | RETURN | LOSS`), `qty_delta`, `unit_cost`, `reference_id`, `note`, `created_at`.
- `replenishment_items`: `id`, `tenant_id`, `product_id`, `suggested_qty`, `manual_qty`, `status` (`PENDING | SKIPPED | ORDERED`), `skip_reason`, `updated_by_user_id`, `updated_at`.
- `unmet_demand_requests`: `id`, `tenant_id`, `requested_name`, `normalized_name`, `request_count`, `last_requested_at`, `reported_by_user_id`, `status` (`OPEN | ADDED_TO_CATALOG | DISMISSED`).

### Promociones y Liquidación
- `promotions`: `id`, `tenant_id`, `name`, `promo_type` (`TWO_FOR_ONE | THREE_FOR_TWO | PERCENT_OFF | FIXED_PRICE | CLEARANCE_STOCK`), `discount_value`, `promo_price`, `starts_at`, `ends_at`, `max_promo_units`, `used_promo_units`, `source_reason` (`EXPIRY | STAGNANT | MANUAL`), `is_active`.
- `promotion_targets`: `id`, `tenant_id`, `promotion_id`, `product_id`, `batch_id` *(opcional cuando liquida un lote puntual)*.

### Cajas, Ventas y Pagos
- `cash_registers`: `id`, `tenant_id`, `branch_id`, `name`, `mp_pos_id`, `mp_external_pos_id`, `mp_qr_image_url`, `mp_qr_template_url`, `is_active`.
- `cash_shifts`: `id`, `tenant_id`, `cash_register_id`, `opened_by_user_id`, `closed_by_user_id`, `opened_at`, `closed_at`, `opening_amount`, `expected_cash_amount`, `declared_cash_amount`, `difference_amount`, `status` (`OPEN | CLOSED`), `summary_json`.
- `cash_movements`: `id`, `tenant_id`, `cash_shift_id`, `user_id`, `type` (`IN | OUT`), `amount`, `reason`, `created_at`.
- `sales`: `id`, `tenant_id`, `branch_id`, `cash_shift_id`, `cashier_user_id`, `sale_number`, `status` (`HELD | PENDING_PAYMENT | COMPLETED | CANCELLED`), `subtotal`, `discount_total`, `total_amount`, `receipt_review_token` *(reservado para valoraciones futuras de clientes)*, `created_at`, `completed_at`.
- `sale_items`: `id`, `tenant_id`, `sale_id`, `product_id`, `product_name_snapshot`, `qty`, `unit_price`, `unit_cost_snapshot`, `promotion_id`, `discount_amount`, `line_total`.
- `payments`: `id`, `tenant_id`, `sale_id`, `method` (`CASH | MERCADOPAGO_QR_POS | MERCADOPAGO_QR_DYNAMIC | MERCADOPAGO_LINK | TRANSFER | CARD_EXTERNAL`), `status` (`PENDING | APPROVED | REJECTED | CANCELLED`), `amount`, `tendered_amount`, `change_amount`, `external_reference`, `mp_order_id`, `mp_payment_id`, `qr_payload`, `checkout_url`, `paid_at`.
- `mp_integrations`: `id`, `tenant_id`, `access_token_encrypted`, `refresh_token_encrypted`, `mp_user_id`, `mp_store_id`, `mp_external_store_id`, `webhook_secret_encrypted`, `connected_at`.

### Notificaciones y Suscripciones Push
- `notifications`: `id`, `tenant_id`, `target_role`, `target_user_id`, `type` (`LOW_STOCK | NEGATIVE_STOCK | EXPIRY_WARNING | STAGNANT_PRODUCT | MP_PAYMENT_APPROVED | SHIFT_DIFF`), `title`, `body`, `action_payload_json`, `read_at`, `created_at`.
- `push_subscriptions`: `id`, `tenant_id`, `user_id`, `endpoint`, `p256dh`, `auth`, `created_at`.

---

## 3. Contratos Clave de API y Tiempo Real

### Eventos WebSocket / SSE (`/realtime` autenticado por JWT + sala `tenant:{tenantId}`)
- `stock.updated`: `{ productId, stockQty, minStockQty, isLowStock, isNegative }`
- `catalog.price_updated`: `{ affectedProductIds, updatedAt }`
- `sale.payment_updated`: `{ saleId, paymentId, cashRegisterId, method, status, amount }`
- `shift.updated`: `{ cashRegisterId, shiftId, status, userId }`
- `notification.created`: `{ notificationId, type, title, body, actionPayload }` *(dispara toast interactivo en clientes conectados; si `type === 'EXPIRY_WARNING' || 'STAGNANT_PRODUCT'`, incluye datos precargados para abrir directo el Wizard de Oferta).*

### Flujo Mercado Pago Dual (Webhook + Polling Resiliente)
1. Al cobrar con `MERCADOPAGO_QR_POS`: el backend publica la orden en `PUT /instore/qr/seller/collectors/{user_id}/stores/{ext_store_id}/pos/{ext_pos_id}/orders` y crea `payment` en estado `PENDING` con `external_reference`.
2. **Camino primario:** recepción en `POST /api/webhooks/mercadopago/:tenantId`, verificación HMAC `x-signature` + consulta de estado a Mercado Pago, cierre atómico de la venta (`COMPLETED`) y emisión de `sale.payment_updated`.
3. **Camino respaldo (polling):** mientras existan pagos `PENDING` recientes (< 10 min) para ese tenant, un job en Redis/worker consulta `merchant_order` / `payments/search` cada 3 s y cierra la venta idempotentemente si el webhook no llegó.

---

## 4. Fases Verticales de Ejecución

### Fase 0 — Bootstrap del Monorepo, Infraestructura Base y Seed del Catálogo Maestro
- **Objetivo:** dejar el workspace listo, tipado estricto y levantando en local con un solo comando, con SSR operativo y catálogo maestro realista cargado.
- **Entregables:**
  - Inicialización Git + `pnpm-workspace.yaml` + `tsconfig.base.json` (`strict: true`, sin `any`), `.nvmrc`/`engines` con Node LTS y `packageManager` fijado.
  - Esqueleto `apps/api` (NestJS + Drizzle + Redis), `apps/web` (Angular 22+ con SSR obligatorio, zoneless por defecto, hidratación, Tailwind + `@angular/pwa`) y `packages/shared`.
  - `docker-compose.yml` con PostgreSQL 16, Redis 7 y perfiles `dev` / `prod` (incluyendo plantilla para despliegue Cloud y despliegue Local + túnel).
  - Scripts de test con Vitest, linter y typecheck en verde.
  - `master_ean_catalog` + migración Drizzle + seed enriquecido (~200–300 productos realistas de kiosco argentino con vida útil, unidad, contenido neto y alícuota) con runner idempotente `pnpm db:seed` / `pnpm db:seed:reset`, fixtures preparados para las fases siguientes y test de idempotencia.
- **Verificación:** `pnpm build` (incluido build server de Angular SSR), `pnpm typecheck`, `pnpm lint`, `pnpm test`, `GET /api/health` devolviendo estado OK de Postgres y Redis, render SSR en desarrollo/producción y `pnpm db:seed` idempotente.

### Fase 1 — Core Multi-Tenant, Auth, Roles, PIN Rápido y Branding
- **Objetivo:** aislamiento multi-tenant probado, login completo, cambio ágil por PIN y personalización visual sin tocar código.
- **Entregables:**
  - Tablas `tenants`, `tenant_modules`, `branches`, `users`, `audit_logs` + migraciones Drizzle.
  - Endpoints `/auth/login`, `/auth/refresh`, `/auth/switch-pin`, gestión de usuarios/roles y CRUD de branding/configuración del tenant (`/tenant/settings`, subida de logo).
  - Aplicación dinámica de tema (logo, nombre, color primario CSS variables) al cargar la PWA.
  - Tests unitarios e integración probando aislamiento estricto entre `Tenant A` y `Tenant B`.
- **Verificación:** suite de pruebas de autorización + aislamiento multi-tenant pasando 100%, flujo login + cambio de cajero por PIN operando en UI móvil y desktop.

### Fase 2 — Catálogo, EAN Maestro, Stock, Importación CSV y Lotes/Vencimientos
- **Objetivo:** carga rápida de mercadería y control preciso de inventario, precios y vencimientos.
- **Entregables:**
  - CRUD de productos (`STANDARD`, `PACK`, `VARIABLE_SERVICE`), categorías y botones rápidos.
  - Lookup por código de barras contra `master_ean_catalog` (con seed inicial de productos argentinos comunes + enriquecimiento automático opcional).
  - Importación/exportación CSV/Excel con validación previa de errores por fila.
  - Remarcación masiva de precios por `%` con previsualización antes de aplicar.
  - Gestión de `product_batches` (fechas de vencimiento), `inventory_movements`, `allowNegativeStock` y reglas de umbral mínimo.
  - Generación automática de `replenishment_items` al caer debajo del mínimo/negativo, con UI para editar cantidades manualmente, marcar productos como *"No reponer"* (`SKIPPED`) y exportar lista para compras.
- **Verificación:** tests de conversión pack→unidad, importación CSV, remarcación masiva, consumo FEFO de lotes y generación/edición manual de lista de reposición.
- **Seed:** amplía el seed con productos de ambos tenants derivados del catálogo maestro, categorías, stock variado (bajo mínimo, cero, negativo), packs, servicios de monto variable, botones rápidos y `product_batches` con fechas relativas a `SEED_REFERENCE_DATE` (por vencer, lejanos, vencidos y consumidos).

### Fase 3 — POS Mobile-First + Desktop, Cajas y Turnos
- **Objetivo:** circuito completo de venta rápida en mostrador (efectivo/externos) y control de caja por turno.
- **Entregables:**
  - Pantalla POS Mobile-First (una mano) + atajos de escritorio; lector cámara (`BarcodeDetector` / `@zxing/browser`) + listener HID USB.
  - Carritos en espera, ítems de monto variable (SUBE/recargas), cantidades decimales manuales, cálculo de vuelto, pagos mixtos y captura en 1 toque de *"Producto pedido no ofrecido"* (`unmet_demand_requests`) desde el buscador del POS.
  - Caché de catálogo en IndexedDB para búsqueda instantánea en mostrador.
  - Flujo completo de `cash_registers`, apertura de turno, ingresos/egresos de caja, cierre con arqueo ciego y resumen de turno.
  - Comprobante digital + impresión navegador (`@media print` 58mm/80mm/A4) + descarga PDF / compartir por WhatsApp.
- **Verificación:** tests de transacción atómica de venta + descuento de stock + registro de turno; prueba E2E de flujo completo Apertura → Venta → Carrito en espera → Cierre con arqueo.

### Fase 4 — Mercado Pago (QR Cartelito, Dinámico, Link), Sincronización Real-Time y Push
- **Objetivo:** cobros digitales sin fricción con confirmación instantánea en todas las cajas y notificaciones al dueño.
- **Entregables:**
  - Configuración de credenciales MP por tenant + alta/vinculación de `POS` por caja + descarga de PDF del cartelito oficial.
  - Flujos de cobro: `MERCADOPAGO_QR_POS`, `MERCADOPAGO_QR_DYNAMIC`, `MERCADOPAGO_LINK` (`Checkout Pro`), webhook `x-signature` + polling de respaldo idempotente.
  - Gateway WebSocket/SSE con Redis Pub/Sub (`stock.updated`, `catalog.price_updated`, `sale.payment_updated`, `shift.updated`).
  - Bandeja de notificaciones in-app + suscripción Web Push (VAPID) por rol/usuario + Vista ejecutiva **"Pulso y Consejos del Dueño"** en vivo dentro de la PWA (ventas del día, más vendidos, menos vendidos, más rentables, faltantes por reponer y ranking de productos solicitados aún no ofrecidos).
- **Verificación:** tests de firma HMAC e idempotencia de webhooks de MP (sin doble acreditación/descuento); prueba en dos navegadores viendo actualización de stock y cobro aprobado en vivo.

### Fase 5 — Vencimientos, Baja Rotación, Ofertas Automáticas y Cartelería PDF/Redes
- **Objetivo:** cerrar el circuito inteligente de liquidación para evitar pérdidas por vencimiento o mercadería parada.
- **Entregables:**
  - Job programado (y trigger bajo demanda) que detecta lotes próximos a vencer (`expiryAlertDays`) y productos estancados (`stagnantDaysThreshold`) sin oferta activa.
  - Emisión de notificación interactiva + toast in-app con acción directa *"Generar oferta y cartel"*.
  - **Wizard de Oferta:** selección de mecánica (`2x1`, `3x2`, `% dto`, `precio promo`, `hasta agotar stock`), tope de unidades/lote y fecha fin.
  - Motor de precios en POS que aplica automáticamente la oferta vigente al escanear el producto y descuenta `used_promo_units` hasta agotarlo.
  - **Generador de Cartelería:** exportación de **PDF imprimible (A4/A5)** para vidriera (con logo del tenant, precio tachado y oferta) + **imagen PNG (1080×1080 / 1080×1920)** lista para compartir en WhatsApp Estados / redes sociales.
- **Verificación:** tests del motor de cálculo de promociones (`2x1`, `%`, tope de unidades), prueba del flujo completo Toast → Wizard → Escaneo con promo aplicada en POS → Generación de PDF y PNG.

### Fase 6 — Hardening `v1.0`, Empaquetado Cloud/Local y Preparación de Módulos Pagos
- **Objetivo:** dejar la versión `v1.0` lista para producción comercial y entrega firmada a clientes.
- **Entregables:**
  - Auditoría Lighthouse PWA (instalabilidad Android/iOS/Desktop), pruebas de micro-corte de red y revisión de seguridad (cifrado de tokens, rate limiting, CORS, headers).
  - Scripts de onboarding de nuevo tenant (Cloud) y kit `docker-compose.local.yml` + script de backup automático `pg_dump` (Local).
  - Verificación de que la tabla `tenant_modules` bloquea correctamente los módulos pagos no contratados (`arca_invoicing`, `suppliers_purchasing`, `customer_credit`, `kits_and_wholesale`, `escpos_and_multibranch`) dejando listas las interfaces para implementarlos en Fases 7+ sin refactorizar el Core.

---

## 5. Siguiente Paso Inmediato

Al aprobar este plan, ejecutaremos la **Fase 0** (bootstrap del monorepo `pnpm`, NestJS, Angular 22+ con SSR, Drizzle/PostgreSQL, Redis, Docker Compose y seed del catálogo maestro EAN) consultando `context7` para fijar las versiones actuales exactas de los frameworks antes de instalar dependencias. Ver [especificación funcional y no funcional](../docs/functional-and-nonfunctional-spec.md).
