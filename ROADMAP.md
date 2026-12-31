# Hoja de Ruta — Versiones Futuras y Evolución Profesional (v1.x → v3.0)

> Documento complementario a [CONTEXT.md](file:///home/carludev/Work/kiosco-app/CONTEXT.md) y al [plan técnico v1.0](file:///home/carludev/Work/kiosco-app/.agents/plans/kiosco-v1-implementation-plan.md). Define la evolución comercial y técnica posterior al lanzamiento de la base `v1.0`, organizada en **módulos pagos activables (`v1.x`)** y **versiones mayores (`v2.0` / `v3.0`)**.

---

## Principio Rector de Evolución

Toda funcionalidad futura se construye sobre el **mismo Core multi-tenant** sin bifurcar el repositorio por cliente:
- Las expansiones `v1.x` se comercializan como **módulos adicionales pagos** activables al instante mediante la tabla `tenant_modules`.
- Las versiones mayores (`v2.0`, `v3.0`) introducen saltos de arquitectura, hardware dedicado, multi-sucursal o automatización avanzada, comercializables como **upgrade de versión** o **plan Pro/Enterprise**.

---

## 1. Expansiones Modulares `v1.1` – `v1.4` (Módulos Adicionales Pagos)

### `v1.1` — Facturación Electrónica ARCA Argentina (`arca_invoicing`)
**Propuesta comercial:** cumplimiento fiscal integrado al flujo de cobro sin salir del POS ni cargar ventas dos veces en el facturador web.

- **Capacidades:**
  - Configuración guiada por tenant: CUIT, condición fiscal (`Monotributo` / `Responsable Inscripto`), carga cifrada de certificado digital `.crt` y clave privada, alta/selección de Punto de Venta Web Services (`RG 4291`), con conmutación limpia entre **Homologación** y **Producción**.
  - Comunicación con **WSAA** (renovación automática y caché de Ticket de Acceso `Token`/`Sign` en Redis) y **WSFEv1** (`FECompUltimoAutorizado`, `FECAESolicitar`, `FEDummy`).
  - Emisión de **Factura A, B y C**, además de **Notas de Crédito/Débito** vinculadas ante anulaciones o devoluciones.
  - Validación de topes vigentes para Consumidor Final sin identificar vs. solicitud obligatoria de DNI/CUIT.
  - Generación de comprobante térmico/PDF con **QR fiscal oficial de ARCA**, CAE y fecha de vencimiento.
  - **Reglas de facturación automática:** por ejemplo, emitir CAE automáticamente ante pagos digitales (Mercado Pago / tarjeta / transferencia) y dejar el efectivo como emisión bajo demanda.
  - **Cola de contingencia:** si los servidores de ARCA demoran o fallan, la venta no se detiene; queda en cola BullMQ/Redis con reintento automático y notificación al dueño si vence un plazo sin CAE.
  - Exportación mensual de comprobantes y alícuotas para el estudio contable.
- **Requisito previo del cliente:** clave fiscal y adhesión del servicio Web Services + Punto de Venta en el portal de ARCA.

### `v1.2` — Proveedores, Compras y Reposición Inteligente (`suppliers_purchasing`)
**Propuesta comercial:** dejar de perder margen por aumentos ocultos de distribuidores y automatizar el pedido semanal.

- **Capacidades:**
  - Catálogo de proveedores (datos fiscales, días de visita/reparto, contacto WhatsApp, condiciones de pago).
  - Registro de **facturas de compra y remitos**: impacta stock, crea lotes nuevos con fecha de vencimiento (`product_batches`) y actualiza el costo histórico.
  - **Alerta de suba de costos ("Escudo contra inflación"):** al registrar una compra con costo mayor al anterior, el sistema calcula el nuevo precio sugerido manteniendo el margen objetivo del rubro y permite actualizar precios en 1 clic.
  - **Lista inteligente de reposición (evolución sobre v1.0):** extiende la lista automática editable de `v1.0` agregando agrupación automática por proveedor habitual, sugerencia de cantidad según velocidad de venta (últimos 14/30 días) —manteniendo los ajustes manuales y exclusiones del dueño— y exportación lista para enviar por WhatsApp.
  - Cuenta corriente con proveedores: registro de pagos parciales/totales y vencimientos de facturas por pagar.

### `v1.3` — Cuenta Corriente de Clientes / "Fiado" Controlado (`customer_credit`)
**Propuesta comercial:** reemplazar el cuaderno de fiado por un control exacto con límite de deuda y cobro rápido por WhatsApp.

- **Capacidades:**
  - Alta de clientes frecuentes con tope máximo de crédito configurable y bloqueo/alerta al superarlo.
  - Cobro en POS con medio de pago "Cuenta Corriente" (también combinable en pagos mixtos).
  - Registro de abonos parciales o cancelación total desde caja (sumando el ingreso al turno activo).
  - Envío automático o en 1 clic de resumen de deuda + **Link de pago Mercado Pago (`Checkout Pro`) por WhatsApp** para que el cliente pague desde su casa y se acredite solo.

### `v1.4` — Combos/Kits y Listas de Precios / Mayoreo (`kits_and_wholesale`)
**Propuesta comercial:** aumentar el ticket promedio en maxikioscos y turnos nocturnos.

- **Capacidades:**
  - **Combos/Kits compuestos:** definición de paquetes (ej. promo bebida + snack o promoción de cafetería) que al venderse descuentan atómicamente el stock de cada producto componente.
  - **Escalas de precios por cantidad (Mayoreo):** hasta N niveles por producto (ej. precio unidad, precio x6, precio bulto cerrado) aplicados automáticamente en el carrito del POS.
  - **Listas de precios por horario o canal:** activación automática de lista "Turno Noche / Delivery" según franja horaria configurable.

---

## 2. Versión Mayor `v2.0` — "MaxiKiosco Pro, Hardware Dedicado & Cadenas"

Orientada a maxikioscos de alto volumen, locales 24 hs y comercios con 2 o más sucursales.

### 2.1 Impresión Térmica Silenciosa (ESC/POS) y Control de Cajón (`escpos_and_multibranch`)
- **Micro-agente local (*Print Bridge*):** servicio liviano instalable en la PC de caja (comunicado por `localhost` / WebSocket o WebUSB/WebSerial donde el hardware lo soporte) para:
  - Imprimir tickets 58mm/80mm en menos de 1 segundo **sin cuadro de diálogo del navegador**.
  - Enviar pulso de **apertura automática del cajón de dinero** al cerrar ventas en efectivo o movimientos de caja.
  - Imprimir etiquetas con código de barras propio para productos sin EAN (panadería, sueltos, combos internos).

### 2.2 Operación Multi-Sucursal y Depósito Central
- Dashboard consolidado del dueño comparando ventas, margen bruto, ticket promedio y stock crítico entre sucursales.
- Catálogo unificado con override opcional de precio/stock por sucursal.
- **Remitos de transferencia interna:** envío de mercadería desde depósito central (o entre sucursales) con estado *En tránsito → Recibido*, evitando desfasajes de inventario.

### 2.3 Integración con Balanzas y Terminales Físicas de Cobro
- **Lectura de códigos EAN de peso/precio variable:** interpretación automática de etiquetas emitidas por balanzas etiquetadoras (prefijos configurables ej. `20` + SKU + peso/importe) para fiambrería, quesos, panificados o golosinas al peso.
- **Lectura directa de balanza conectada por puerto serial/USB** mediante el puente local de hardware.
- **Mercado Pago Point / Integración con terminal física:** envío del monto desde el POS directo al lector Point del mostrador cuando la API/cuenta del comercio lo soporte, evitando errores de tipeo manual.

### 2.4 Modo Offline Profundo (*Outbox Pattern*)
- Evolución de la caché IndexedDB de `v1.0` a una **cola transaccional offline bidireccional**:
  - Permite operar ventas en efectivo, turnos y consultas durante cortes prolongados de internet (días).
  - Sincronización automática ordenada al recuperar conectividad, con reglas claras de resolución de conflictos de stock/precios y bitácora de auditoría de operaciones offline.

### 2.5 Control Operativo y Prevención de Pérdidas (Locales 24 hs)
- **Alertas antifraude / anomalías en vivo:** detección de patrones sospechosos (muchas anulaciones seguidas, descuentos manuales repetidos por un mismo cajero, apertura de cajón sin venta asociada, diferencias reiteradas en cierres).
- **Registro básico de asistencia de turnos:** historial de horarios reales de apertura/cierre por usuario y duración efectiva de cada turno.

---

## 3. Versión Mayor `v3.0` — "Ecosistema Digital, IA Operativa y Plataforma B2B"

Orientada a convertir el producto en una plataforma integral de comercio minorista y escalar tu negocio como proveedor SaaS.

### 3.1 Tienda Express / App de Clientes & Sistema de Valoraciones
- Vidriera web / app móvil para clientes del barrio vinculada al stock real del kiosco (opcional por comercio).
- El cliente arma su pedido desde el celular, elige **Retiro sin fila** o **Envío cercano**, paga con Mercado Pago y el pedido entra con alerta sonora en tiempo real a la pantalla del cajero.
- Generación de código QR físico para pegar en la puerta/vidriera ("Pedí desde acá cuando hay fila o turno noche cerrado").
- **Endpoints de valoración verificada de atención y productos (`POST /api/public/:tenantSlug/reviews`):**
  - Accesible mediante QR/enlace del comprobante (`receipt_review_token`) o directamente desde la futura App de clientes tras concretar una compra.
  - Permite puntuar la **atención recibida** (asociada al turno/cajero de la venta) y **valorar individualmente los productos adquiridos** (estrellas + comentario opcional).
- **Captura de demanda insatisfecha desde clientes:** cuando un cliente busca en la tienda/app un artículo que el kiosco no ofrece o sugiere uno nuevo, se acumula automáticamente en `unmet_demand_requests`.

### 3.2 Automatización, Consejos Comerciales e Inteligencia Operativa (IA)
- **Carga de compras por foto de factura / remito (OCR + IA):** el dueño saca una foto a la boleta del distribuidor desde el celular; el sistema extrae ítems, cantidades y costos nuevos, los mapea al catálogo y propone actualizar stock y precios de venta con un toque.
- **Tablero de Consejos Estratégicos para el Dueño:**
  - Cruce automático de **más vendidos**, **menos vendidos / estancados**, **mejor valorados por los clientes** (de atención y producto) y **alertas tempranas por mala valoración en un turno**.
  - **Ranking de productos más solicitados que el kiosco aún no ofrece:** combina lo anotado en mostrador (`v1.0`), las búsquedas sin resultado de la App de clientes y —de forma *opt-in* anonimizada en la nube— sugerencias de artículos tendencia en kioscos similares de la zona comparados contra `master_ean_catalog`.
- **Predicción de demanda y quiebre de stock:** estimación de días de cobertura real por producto considerando día de la semana (ej. pico de bebidas viernes/sábado) para anticipar faltantes antes del fin de semana.
- **Recomendador inteligente de ofertas:** además de vencimientos y baja rotación, detecta productos que suelen comprarse juntos para sugerir combos rentables y generar la cartelería PDF/redes automáticamente.

### 3.3 Consola Super-Admin B2B (Tu Panel de Gestión Comercial)
Herramienta interna exclusiva para administrar tu negocio de venta del software:
- **Gestión de Tenants y Licencias:** alta guiada de nuevos kioscos (Cloud o emisión de archivo/clave de licencia para instancias Locales), activación en 1 clic de módulos pagos (`tenant_modules`) y control de fechas de vencimiento de mantenimiento/hosting.
- **Cobro automático de abonos:** integración de suscripciones recurrentes (Mercado Pago Suscripciones) para clientes con hosting nube o plan de soporte mensual, con recordatorios y suspensión gradual ante mora.
- **Telemetría y Salud de Flota:** monitoreo de versiones desplegadas (`v1.0.x` vs `v2.0`), estado de certificados ARCA próximos a vencer, alertas de backups fallidos y errores críticos reportados.

---

## 4. Reglas de Arquitectura desde `v1.0` para No Bloquear el Futuro

Para que pasar de `v1.0` a `v1.x`, `v2.0` y `v3.0` sea aditivo y sin reescrituras costosas, el desarrollo desde la **Fase 0** debe respetar estas salvaguardas:

1. **IDs UUID (v4 o v7) generados en aplicación:** permite futura sincronización offline (*Outbox*) y fusión multi-sucursal sin colisiones de claves autoincrementales.
2. **Snapshots históricos en cada venta (`sale_items`):** guardar `product_name_snapshot`, `unit_price`, `unit_cost_snapshot` y alícuota/tasa al momento de la venta, garantizando que reportes de ganancia, ARCA y auditorías no se alteren si el producto cambia después.
3. **Interfaces desacopladas (Puertos y Adaptadores):**
   - `PaymentGatewayPort` (hoy Mercado Pago QR/Links → mañana Point, QR Interoperable, etc.).
   - `FiscalInvoicingPort` (hoy interfaz nula/no-op en v1.0 → mañana ARCA WSFEv1 sin tocar el controlador de ventas).
   - `PrintDriverPort` (hoy PDF/navegador → mañana agente ESC/POS silencioso).
4. **Eventos de dominio internos en NestJS:** cada venta cerrada (`sale.completed`), cambio de stock (`inventory.adjusted`) o cierre de turno (`cash_shift.closed`) emite un evento interno al que se suscriben hoy WebSockets/Push/Promos, y mañana ARCA, antifraude y analítica sin acoplar módulos entre sí.
5. **Versionado Semántico Estricto (`MAJOR.MINOR.PATCH`):**
   - `PATCH` (`1.0.x`): bugs y seguridad (entrega gratuita según contrato).
   - `MINOR` (`1.x.0`): incorporación de módulos opcionales activables por licencia.
   - `MAJOR` (`2.0.0`, `3.0.0`): saltos mayores de plataforma comercializados como actualización mayor.
6. **Token verificable de compra en comprobantes (`receipt_review_token`):** reservado desde `v1.0` en `sales` para habilitar en `v3.0` la valoración de atención y de productos adquiridos sin migraciones disruptivas.
