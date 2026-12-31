# KioscoApp — Contexto del Producto, Alcance v1.0 y Límites Comerciales

> Documento maestro de definiciones de producto, negocio y arquitectura para retomar el proyecto sin reconstruir decisiones.

---

## 1. Visión y Modelo Comercial

Aplicación profesional para **kioscos y maxikioscos de Argentina**, diseñada como **Core único multi-tenant y modular** con dos modalidades de entrega sobre exactamente el mismo código base:

1. **Nube (SaaS Multi-Tenant):** múltiples comercios aislados por `tenant_id`, con abono mensual por hosting, respaldos, monitoreo y mantenimiento.
2. **Instalación Local (Licencia fija):** despliegue del mismo stack contenedorizado (`Docker Compose`) en el local del cliente con 1 tenant activo.

### Reglas Comerciales y Límites Contractuales (base para acuerdo con clientes)

- **Requisito obligatorio de conectividad:** el comercio debe contar con conexión a internet estable. La arquitectura es PWA con caché local para agilidad y tolerancia a micro-cortes, pero requiere internet para HTTPS válido (cámara móvil, Service Worker, Web Push), sincronización, Mercado Pago y módulos fiscales.
- **Versión base probada (`v1.0`):** se entrega con el alcance cerrado definido en la sección 2, personalizable sin modificar código fuente (logo, nombre comercial, colores, datos del ticket y parámetros operativos).
- **Garantía y actualizaciones:**
  - **Incluidos sin cargo:** parches de seguridad y corrección de errores comprobados sobre la versión contratada (`v1.0.x`).
  - **Cotizados aparte:** activación de módulos pagos adicionales, versiones mayores (`v2.0+`) y desarrollos a medida solicitados por el cliente.
- **Exclusiones explícitas en `v1.0`:**
  - No incluye integración con controladores fiscales físicos antiguos ni lectura directa por puerto serial de balanzas electrónicas.
  - No incluye operación permanente 100% desconectada sin acceso a internet.
  - No incluye impresión térmica silenciosa sin diálogo del navegador (cubierto en módulo adicional futuro).

---

## 2. Alcance Funcional Cerrado — Base `v1.0`

### 2.1 Multi-Tenancy, Usuarios y Personalización
- Aislamiento estricto por `tenant_id` en base de datos, caché y eventos en tiempo real.
- Registro de comercio, sucursal principal, múltiples cajas y usuarios con roles: `OWNER` (Dueño), `MANAGER` (Encargado), `CASHIER` (Cajero) y `STOCKER` (Repositor).
- Cambio rápido de operador en mostrador mediante **PIN numérico de 4 dígitos** sin cerrar sesión completa del dispositivo.
- Auditoría de acciones sensibles (anulaciones, descuentos manuales, ajustes de stock, cambios de precio, cierres con diferencia).
- Personalización por tenant: logo, nombre comercial, color primario, datos de encabezado/pie de comprobante y banderas operativas (`allowNegativeStock`, `blindCashClose`, `expiryAlertDays`, `stagnantDaysThreshold`).

### 2.2 Catálogo, Stock, Precios y Catálogo EAN Compartido
- **Catálogo maestro EAN compartido:** base global de productos de consumo masivo (autocompleta nombre, marca y categoría al escanear un código de barras por primera vez).
- Tipos de ítem soportados:
  - **Producto estándar** (unidad).
  - **Pack / bulto** con factor de conversión sobre el mismo stock base (ej. pack x12 descuenta 12 unidades).
  - **Producto de monto variable / servicio** (ej. carga SUBE, recarga virtual): permite ingresar importe libre en caja y se contabiliza separado de la mercadería para no distorsionar margen ni inventario.
  - **Venta fraccionada manual:** soporte de cantidades decimales (ej. `0.250` kg) ingresadas manualmente.
- **Importación y exportación CSV/Excel** para carga inicial de catálogo y actualización masiva de precios.
- **Remarcación masiva de precios:** aumento o descuento por porcentaje sobre categoría, selección o lista, con cálculo de margen sobre costo.
- **Stock mínimo y alertas:** avisos de stock bajo y sin stock en tiempo real.
- **Stock negativo configurable:** opción para permitir ventas aun con stock en `0`, generando alerta automática al dueño para regularizar la compra.
- **Lista automática de reposición editable:** generación automática de lo que falta comprar/reponer según stock mínimo y stock negativo, permitiendo al dueño ajustar cantidades manualmente, marcar ítems como *"No reponer / Omitir"* (por decisión comercial o baja rotación) y exportar el listado final por WhatsApp, PDF o CSV.

### 2.3 Vencimientos, Productos Estancados y Generador de Ofertas (PDF + Redes)
- **Control opcional de lotes y vencimientos (`product_batches`):** carga de cantidad y fecha de vencimiento por lote; descuento automático en orden FEFO (primero en vencer, primero en salir).
- **Detección automática de oportunidades de liquidación:**
  - Productos con lotes próximos a vencer (umbral configurable, por defecto **21 días / 3 semanas**).
  - Productos estancados (sin movimientos de venta en los últimos `N` días configurables).
- **Flujo interactivo Toast → Wizard → POS + Cartelería:**
  1. **Aviso proactivo:** toast interactivo in-app (y notificación al dueño/encargado): *"El lote de [Producto] (X u.) vence en 3 semanas. ¿Deseás generar una oferta y cartel imprimible?"*
  2. **Wizard guiado de oferta:** solicita tipo de promo (`2x1`, `3x2`, descuento `%`, precio promocional fijo o precio especial *hasta agotar stock*), cantidad/lote máximo afectado y vigencia.
  3. **Activación inmediata en POS:** al escanear el producto en cualquiera de las cajas, la promo se aplica automáticamente y se desactiva al vencer o agotarse el stock asignado.
  4. **Generador de piezas promocionales:**
     - **PDF imprimible (A4 / A5)** para vidriera o mostrador (logo del kiosco, producto, precio anterior tachado, oferta destacada, etiqueta *"Hasta agotar stock"* / vigencia).
     - **Imagen descargable/compartible (PNG)** en formato optimizado para redes sociales y estados de WhatsApp/Instagram.

### 2.4 Punto de Venta (POS) Mobile-First y Desktop
- Interfaz PWA instalable y usable con una sola mano en celulares, y atajos de teclado en PC.
- **Escaneo dual:** cámara del dispositivo (`BarcodeDetector` + fallback `@zxing/browser`) y lector USB/Bluetooth HID (detección global de ráfaga de teclado terminada en `Enter`).
- **Agilidad en mostrador:** búsqueda instantánea con caché local, grilla de botones rápidos/favoritos, carritos en espera (tickets paralelos), descuentos manuales con permiso de rol y botón rápido **"Anotar producto pedido no ofrecido"** cuando un cliente consulta por algo que el kiosco aún no vende.
- **Vista ejecutiva móvil ("Pulso y Consejos del Dueño"):** integrada en la misma PWA para consultar ventas del día en vivo, desglose por medio de pago, ganancia bruta estimada, ticket promedio, estado de cajas y **consejos accionables**: productos más vendidos, menos vendidos (candidatos a liquidación o a no reponer), más rentables y ranking de productos más solicitados que el kiosco todavía no ofrece.

### 2.5 Cajas y Turnos
- Múltiples cajas simultáneas por sucursal.
- Apertura con monto inicial de efectivo.
- Registro de ingresos y retiros manuales de caja (sangrías, pagos menores) con motivo obligatorio.
- Cierre de turno con arqueo (modo asistido o **arqueo ciego** configurable), cálculo de diferencia y resumen por medio de pago.

### 2.6 Pagos y Mercado Pago
- **Efectivo:** cálculo rápido de vuelto y registro en caja.
- **Pagos mixtos:** dividir una venta entre múltiples medios (ej. efectivo + QR Mercado Pago).
- **Transferencias y tarjetas externas:** registro manual con recargo/nota configurable.
- **Mercado Pago integrado por comercio:**
  - Asociación de cada caja física del kiosco a un `POS` de Mercado Pago (descarga del cartelito QR fijo oficial).
  - **QR fijo en cartelito (Modelo Atendido / In-Store Orders):** el cajero envía el cobro a su caja; el cliente escanea el cartelito físico del mostrador y paga el importe exacto.
  - **QR dinámico en pantalla:** para cobros móviles sin cartelito fijo.
  - **Link de pago web (`Checkout Pro`):** enlace compartible por WhatsApp o navegador.
  - **Confirmación resiliente:** recepción por webhook validado (`x-signature`) + polling activo de respaldo cada 2–3 segundos desde el backend para entornos locales detrás de router/NAT.

### 2.7 Sincronización Instantánea, Notificaciones y Comprobantes
- **Sincronización en vivo (WebSockets / SSE + Redis Pub/Sub):** actualización inmediata entre dispositivos del mismo tenant para stock, precios, estado de cobro de Mercado Pago, ofertas activas y estado de cajas.
- **Notificaciones en tiempo real:** in-app (sonido/toast/bandeja) y **Web Push (VAPID)** configurables por usuario/rol para stock crítico, pagos acreditados, diferencias en cierre de caja y alertas de vencimiento/baja rotación.
- **Comprobantes `v1.0`:** vista digital, descarga en PDF, envío por WhatsApp e impresión estándar del navegador (`@media print` adaptado a 58mm/80mm y A4).

---

## 3. Módulos Adicionales Pagos (`tenant_modules`)

Cada módulo vive en el mismo repositorio protegido por flags de habilitación por `tenant_id` (`tenant_modules`):

| Código de Módulo | Capacidades incluidas |
| :--- | :--- |
| `arca_invoicing` | Facturación Electrónica ARCA Argentina (`WSAA` + `WSFEv1`), certificados cifrados por tenant, Facturas A/B/C, Notas de Crédito, QR fiscal en ticket/PDF y cola de reintentos ante contingencia. |
| `suppliers_purchasing` | Gestión de proveedores, carga de remitos/facturas de compra, historial de costos y lista inteligente de reposición agrupada por proveedor. |
| `customer_credit` | Cuenta corriente ("fiado") de clientes, límites de deuda, pagos parciales y envío de resumen/link de pago por WhatsApp. |
| `kits_and_wholesale` | Combos/kits que descuentan stock de múltiples componentes y escalas automáticas de precios mayoristas o por turno horario. |
| `escpos_and_multibranch` | Puente local de impresión térmica silenciosa (ESC/POS + apertura de cajón) y operación multi-sucursal con transferencia de stock. |

---

## 4. Stack Tecnológico Confirmado

- **Monorepo:** `pnpm` workspaces (`apps/api`, `apps/web`, `packages/shared`).
- **Backend (`apps/api`):** NestJS + TypeScript estricto (prohibido `any`) + PostgreSQL + Drizzle ORM + Redis (Pub/Sub + colas/jobs programados).
- **Frontend (`apps/web`):** Angular 22+ (Standalone, Zoneless, Signals-first, `@angular/pwa`) + Tailwind CSS + IndexedDB para caché rápido de catálogo y resiliencia ante micro-cortes.
- **Infraestructura:** Docker Compose (despliegue Cloud Multi-Tenant o Local con HTTPS/túnel).
