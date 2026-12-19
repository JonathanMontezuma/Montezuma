# JMA Montezuma (v0.7.1)

Aplicación móvil nativa para Android desarrollada en **Kotlin** para gestión de punto de venta, inventario, clientes, reportes y cierre de caja con operación 100 % local (sin conexión a internet) mediante **SQLite**.

---

## Características principales (hasta v0.7.1)

* **Identidad y acceso:**
  * Pantalla de inicio con logo oficial **JMA Montezuma** (paleta oscura con acentos azul eléctrico) y autenticación segura mediante contraseñas derivadas con **PBKDF2**.
  * Gestión de roles (**Administrador** y **Vendedor**): alta, activación/desactivación, restablecimiento de contraseña y eliminación con autorización administrativa.
* **Ventas y cobros:**
  * Carrito de compras con cálculo de ITBMS, peso opcional y descuentos por producto.
  * Cobro en efectivo (con cálculo de cambio) y confirmación manual de pagos por **Yappy**.
  * Generación de comprobante interno en **PDF** con datos del comercio y opción de compartir.
  * Anulación y devolución completa de ventas con autorización administrativa, motivo obligatorio, reversión de existencias y registro de auditoría.
* **Escáner de códigos de barras:**
  * Lectura local sin internet mediante cámara integrada (**ZXing Embedded**) al registrar productos y durante la venta.
  * Soporte para lectores Bluetooth tipo teclado.
* **Inventario y catálogo:**
  * Registro de productos y clientes (cédula, nombre y correo).
  * Descuento automático de existencias al confirmar ventas y ajustes manuales auditados con validación de saldo no negativo (`stock_movements`).
* **Informes y cierre de caja:**
  * Reportes filtrados por rango de fechas, método de pago y vendedor.
  * Arqueo y cierre de caja con cálculo de efectivo esperado, contado, diferencia, observaciones e historial local.
* **Configuración del negocio:**
  * Personalización de datos fiscales/comerciales, número Yappy, símbolo de moneda y mensaje al pie del recibo.

---

## Requisitos técnicos

* **Lenguaje:** Kotlin (Android nativo)
* **Base de datos:** SQLite local (versión 6)
* **SDK:** `minSdk 26` | `compileSdk 35` | `targetSdk 35`

---

## Cómo compilar el APK

### Opción A: Automática en GitHub (GitHub Actions)
1. Ve a la pestaña **Actions** en este repositorio.
2. Selecciona el flujo **Build Android APK** y ejecuta **Run workflow** (o haz un push a `main`).
3. Al finalizar, descarga el archivo desde la sección **Artifacts**.

### Opción B: Localmente en Android Studio
1. Descarga y descomprime el archivo ZIP del proyecto.
2. Abre la carpeta `JMA_MONTEZUMA_POS` en **Android Studio**.
3. Espera a que Gradle sincronice las dependencias.
4. En el menú superior, selecciona **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

---

## Pendiente para próximas versiones
* Devoluciones parciales.
* Aislamiento completo de datos para múltiples negocios.
* Impresión térmica real vía Bluetooth (58 mm).
* Rediseño integral de pantallas secundarias y pruebas en dispositivo físico.
