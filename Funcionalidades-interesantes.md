# Funcionalidades interesantes

| # | Funcionalidad | Archivo | Línea de inicio |
|---|---|---|---|
| 1 | Búsqueda de productos por nombre | `app/Http/Controllers/ProductController.php` | 20 |
| 2 | Comparador con cuadro comparativo | `app/Models/ProductComparator.php` | 36 (`generarCuadroComparativo`) |
| 3 | Verificador de compatibilidad entre componentes | `app/Models/ComponentCompatibility.php` | 18 (`evaluarCompatibilidad`); `ProductComparator.php` 54 (`verificarArmado`) |
| 4 | Procesamiento de pedido y factura | `app/Models/Order.php` | 124 (`procesarPedido`), 190 (`cancelarPedido`), 214 (`generarFactura`) |
| Extra | Validación de tarjeta con algoritmo de Luhn | `app/Models/PaymentMethod.php` | 131 (`validarLuhn`) |

## Descripción
1. **Búsqueda:** filtra el catálogo por coincidencia parcial en el nombre (`buscar`).
2. **Comparador:** cada usuario tiene su comparador y ve precio, stock y disponibilidad lado a lado.
3. **Compatibilidad:** evalúa cada par de productos. Dos del mismo tipo no son compatibles; existe una matriz de reglas manuales en `product_compatibilities`, y si no hay regla se asume compatibilidad dentro de la misma categoría.
4. **Pedido:** valida stock, cobra, descuenta inventario, marca el pedido como pagado y vacía el carrito en una transacción. Al cancelar un pedido pagado se devuelve el stock.

> Verifiquen los números de línea después de aplicar los cambios de Pint o los headers de autor, porque las líneas se desplazan.