<div align="center">

  <img src="assets/logo.png" alt="GestionArte Logo" width="130" />

  # GestionArte POS Desktop
  ### Sistema Integral de Punto de Venta y Gestión Comercial para Kioscos y Comercios Minoristas

  [![Versión](https://img.shields.io/badge/Versi%C3%B3n-2.0-2e7d32?style=for-the-badge)](https://github.com/PauloTorres12/Gestionarte)
  [![Plataforma](https://img.shields.io/badge/Plataforma-Windows%2010%20%7C%2011-0078D6?style=for-the-badge&logo=windows)](https://github.com/PauloTorres12/Gestionarte)
  [![Offline First](https://img.shields.io/badge/Arquitectura-100%25%20Offline-success?style=for-the-badge)](https://github.com/PauloTorres12/Gestionarte)
  [![Licencia](https://img.shields.io/badge/Licencia-Comercial%20Perpetua-orange?style=for-the-badge)](https://github.com/PauloTorres12/Gestionarte)

  <br>

  <p align="center">
    <strong>Software de escritorio ágil, robusto y sin costos mensuales para el control integral de ventas, inventario y caja.</strong>
  </p>

</div>

---

## Interfaz del Sistema

### Pantalla Principal de Cobro (Punto de Venta)
> Diseñada para operaciones continuas en mostrador mediante teclado, atajos directos (F3, F5) o lector de códigos de barras.
<div align="center">
  <img src="assets/screenshots/03_pos_ventas.png" alt="Punto de Venta POS" width="95%" />
</div>

<br>

### Módulos Integrados

| Control de Acceso y Turnos | Apertura y Arqueo de Caja |
| :---: | :---: |
| <img src="assets/screenshots/01_login.png" alt="Login" width="100%"/> | <img src="assets/screenshots/02_apertura_caja.png" alt="Apertura de Caja" width="100%"/> |
| **Inicio de sesión seguro** con perfiles diferenciados (Administrador y Empleado). | **Arqueo ciego:** El cajero declara el efectivo contado sin acceso al saldo teórico del sistema. |

| Reportes Estadísticos y Rendimiento | Cuentas Corrientes de Clientes |
| :---: | :---: |
| <img src="assets/screenshots/04_reportes_estadisticas.png" alt="Reportes" width="100%"/> | <img src="assets/screenshots/06_cuentas_corrientes.png" alt="Cuentas Corrientes" width="100%"/> |
| Métricas de facturación por período, márgenes de ganancia y rotación de productos. | Control de saldos pendientes, límites de crédito y comprobantes de entrega a cuenta. |

| Listados Generales e Informes | Configuración del Sistema y Tickets |
| :---: | :---: |
| <img src="assets/screenshots/05_listados.png" alt="Listados" width="100%"/> | <img src="assets/screenshots/08_ajustes_sistema.png" alt="Ajustes" width="100%"/> |
| Exportación e impresión rápida de listas de precios, compras y cierres históricos. | Personalización de datos fiscales, recargos por medio de pago y formato de comprobante. |

---

## Ventajas Operativas

La gran mayoría de los sistemas comerciales dependen de navegadores web y conexión constante a internet, generando demoras en la atención o caídas imprevistas de servicio.

GestionArte fue construido como una aplicación de escritorio nativa para garantizar rendimiento continuo:
* **Velocidad de respuesta:** Consultas y autocompletado en memoria RAM en milisegundos, tanto por teclado como por lector de códigos.
* **Operación 100% offline:** El comercio continúa operando sin depender de conexión a internet ni servidores externos.
* **Sin cuotas mensuales recurrentes:** Modelo de licenciamiento perpetuo. La base de datos y la información comercial residen exclusivamente en la computadora del cliente.
* **Compatibilidad de hardware:** Optimizado para funcionar fluidamente en computadoras estándar y notebooks (resolución 1366x768 o superior).

---

## Funcionalidades Principales

### 1. Punto de Venta (POS)
* **Búsqueda instantánea:** Autocompletado dinámico por nombre, descripción o código de barras.
* **Venta unitaria y fraccionada:** Soporte para artículos comercializados por peso (balanza) con cálculo decimal.
* **Medios de pago múltiples:** Efectivo, tarjetas de débito/crédito, transferencias y cuentas corrientes.
* **Recargos y descuentos automáticos:** Configuración de porcentajes según la vía de cobro empleada.
* **Impresión de comprobantes:** Compatible con impresoras térmicas (58mm y 80mm) y generación de tickets de control interno.

### 2. Gestión de Turnos y Cierres de Caja
* **Apertura de turno:** Registro formal del fondo inicial de cada jornada.
* **Arqueo ciego de seguridad:** Al finalizar el turno, el operador debe declarar el efectivo físico contado sin visualizar el saldo del sistema, evitando manipulaciones o ajustes arbitrarios.
* **Cálculo de diferencias:** Identificación automática de sobrantes y faltantes con detalle de hora y usuario responsable.
* **Registro de gastos y retiros:** Asiento directo de salidas de dinero desde el mostrador.
* **Control de turnos pendientes:** Notificación preventiva al iniciar el día si existen cajas previas sin cerrar.

### 3. Control de Stock e Inventario
* **Alertas de stock crítico:** Señalización inmediata de productos por debajo del umbral mínimo.
* **Ajustes de precios masivos:** Actualización de listas completas por porcentaje o categoría ante cambios de lista de proveedores.
* **Importación y exportación (Excel / CSV):**
  - Carga masiva de artículos en segundos reconociendo códigos, rubros y costos.
  - **Selector de modo de stock:** Opción para *Sumar al stock existente* (recepción de mercadería) o *Reemplazar stock actual* (relevamiento e inventario físico).
* **Registro de auditoría:** Historial detallado de modificaciones de precios y stock con identificación de fecha y usuario.

### 4. Cuentas Corrientes y Proveedores
* **Gestión de deudas de clientes:** Consulta inmediata de saldos deudores, historial de compras y pagos a cuenta.
* **Límites de crédito:** Asignación de topes de deuda por cliente.
* **Control de proveedores:** Directorio de distribuidores, facturas de compra y pagos programados.

### 5. Reportes y Seguridad
* **Estadísticas de facturación:** Informes por día, semana, mes y medios de cobro.
* **Perfiles de acceso:** Nivel Administrador con permisos totales y nivel Empleado con accesos restringidos a funciones sensibles.
* **Cifrado de credenciales:** Almacenamiento seguro de contraseñas bajo algoritmo Bcrypt.
* **Respaldos de base de datos:** Generación y restauración de copias de seguridad en un solo paso.

---

## Requisitos Técnicos

| Componente | Especificación Recomendada |
| :--- | :--- |
| **Sistema Operativo** | Windows 10 / Windows 11 (64 bits) |
| **Procesador** | Intel Core i3 / Celeron de generación reciente / AMD Ryzen 3 o superior |
| **Memoria RAM** | 4 GB mínimo (8 GB recomendado) |
| **Almacenamiento** | 300 MB de espacio disponible en disco |
| **Resolución de Pantalla** | 1366x768 píxeles o superior |
| **Periféricos** | Lector de código de barras USB/inalámbrico e impresora térmica de tickets (58mm/80mm) |

---

## Preguntas Frecuentes

<details>
<summary><strong>¿El sistema requiere conexión a internet para operar?</strong></summary>
<br>
No. Funciona de forma 100% local y autónoma. El mostrador continúa cobrando y registrando movimientos independientemente del estado de la red.
</details>

<details>
<summary><strong>¿Cuál es la modalidad de cobro del software?</strong></summary>
<br>
GestionArte se comercializa mediante licencia única y perpetua por equipo. No existen abonos mensuales obligatorios para el uso del sistema.
</details>

<details>
<summary><strong>¿Se pueden importar listas de productos desde Excel?</strong></summary>
<br>
Sí. El sistema incluye un módulo de importación compatible con formatos XLSX y CSV para incorporar catálogos extensos en segundos, asignando códigos, rubros y costos.
</details>

<details>
<summary><strong>¿Cómo se resguardan los datos del negocio?</strong></summary>
<br>
A través del módulo integrado de copias de seguridad. El archivo generado puede trasladarse a cualquier unidad externa o nueva computadora para reanudar operaciones inmediatamente.
</details>

<details>
<summary><strong>¿Qué accesorios de mostrador son compatibles?</strong></summary>
<br>
Cualquier lector de códigos de barras estándar (USB o inalámbrico) y cualquier impresora térmica de recibos (58mm u 80mm) con controlador para Windows.
</details>

---

## Distribución y Licenciamiento

GestionArte se entrega como un paquete de instalación directa, vinculado al identificador de hardware del equipo (Machine ID):
1. **Instalación:** Ejecutable autónomo sin requerimiento de servidores de bases de datos externos.
2. **Activación:** Emisión de clave de activación única para la computadora de destino.
3. **Puesta en marcha:** Asistencia en la configuración inicial de datos fiscales y carga del catálogo inicial.

---

## Contacto Comercial

Para consultas comerciales, cotizaciones o solicitud de demostración:

* **Desarrollo y Ventas:** Paulo Torres
* **Email:** [torrespaulo33@gmail.com](mailto:torrespaulo33@gmail.com)
* **Perfil en GitHub:** [@PauloTorres12](https://github.com/PauloTorres12)

---

<div align="center">
  <sub>GestionArte © 2026. Todos los derechos reservados.</sub>
</div>
