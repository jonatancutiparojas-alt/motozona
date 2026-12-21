# MOTOZONA — Sistema Web E-Commerce de Repuestos y Accesorios para Moto

Proyecto académico desarrollado por **Yhonatan Rojas Cutipa** en **PHP**, **HTML5**, **CSS3**, **JavaScript** y **MySQL/MariaDB** sobre **XAMPP**, diseñado para la gestión y venta de repuestos, modelos compatibles y equipamiento de protección para motocicleta.

## 1. Alcance y módulos del sistema

- **Catálogo de repuestos (37 ítems):** códigos de producto (como `REP-001`, `REP-002`, `REP-003`), categorías (`Frenos`, `Motor y Encendido`, `Transmisión`), modelos compatibles, variantes/acabados, stock visible y descuentos promocionales.
- **Autenticación y roles:** inicio de sesión y cierre de sesión para **Cliente** y **Admin**, mostrando el usuario y rol activos en la interfaz.
- **Carrito de compras en sesión:** almacenamiento en `$_SESSION['cart']`, control de cantidades, cálculo de subtotales, eliminación de ítems y vaciado del carrito.
- **Checkout con billeteras digitales (Yape / Plin):** selector dinámico mediante `cambiarPago()`, campo oculto `metodo_pago` y renderizado de QR (con soporte en base64 para evitar errores `404` por rutas estáticas).
- **Procesamiento de pedidos (`procesar_pedido.php`):** validación de compra, registro de orden y descuento automático de stock.
- **Documentación interna:** archivo `LEEME_INSTRUCCIONES` con pautas operativas del proyecto.

## 2. Arquitectura y estructura de carpetas

```text
motozona/
├── assets/
│   └── img/               # Recursos gráficos y códigos QR
├── database/              # Scripts SQL de tablas y datos iniciales
├── index.php              # Catálogo, carrito y pasarela de pago Yape/Plin
├── login.php              # Autenticación de usuarios (Cliente / Admin)
├── procesar_pedido.php    # Registro de pedido y descuento de stock
├── LEEME_INSTRUCCIONES    # Guía interna de referencia
└── README.md              # Documentación principal del repositorio
