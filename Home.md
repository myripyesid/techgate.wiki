# TechGate

Tienda web de productos tecnológicos con catálogo, carrito, pedidos con factura, formas de pago, comparador de productos y verificador de compatibilidad de componentes. Desarrollada en Laravel con MySQL bajo arquitectura monolítica MVC.

**Integrantes:**
- **Marbin** — Arquitecto
- **Santiago** — Desarrollador
- **Kevin** — Desarrollador

**Repositorio:** https://github.com/myripyesid/techgate

## Páginas del wiki
- [Entregable](Entregable)
- [Guía de estilo de programación](Guia-de-estilo)
- [Reglas de programación](Reglas-de-programacion)
- [Funcionalidades interesantes](Funcionalidades-interesantes)
- [Pantallazos](Pantallazos)

## Reparto de clases

| Integrante | Rol | Clases | Controladores y vistas |
|---|---|---|---|
| Marbin | Arquitecto | Producto, Comparador de productos, Compatibilidad entre componentes | `ProductController`, `ProductComparatorController`, `ComponentCompatibilityController`, CRUD admin de Productos |
| Santiago | Desarrollador | Carrito de compras (`Cart`, `CartItem`), Pedido (`Order`, `OrderItem`), Formas de pago | `CartController`, `OrderController`, `PaymentMethodController`, gestión admin de pedidos |
| Kevin | Desarrollador | Usuario, Categorías | `AuthController`, `ProfileController`, `CategoryController`, CRUD admin de Categorías |

Marbin, además, revisa cada commit y push, mantiene el wiki y despliega en GCP.


-----------------------------------------
# Reglas de programación

Si un push no cumple estas reglas, se remite a esta página y el arquitecto puede revertirlo.

## Git
1. Prohibido hacer commit directo a `main`; se trabaja en `feature/*`, `bugfix/*` o `refactor/*`.
2. Todo cambio entra por Pull Request revisado por el arquitecto.
3. Mensajes de commit con prefijo: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`.

## Rutas
1. Toda ruta apunta a un método de controlador, nunca a un closure con lógica.
2. Las rutas del administrador van bajo `/admin/*` con el middleware `admin`.
3. Toda ruta lleva `->name()`, y las vistas usan `route()`, nunca URLs escritas a mano.

## Controladores
1. Nunca usar `echo`, `dd()` ni `var_dump()`.
2. Validar con `$request->validate()` o un `FormRequest`.
3. Sin lógica de negocio: se delega al modelo (por ejemplo `Order::procesarPedido()`).
4. Los controladores del admin son distintos a los del usuario final.

## Modelos
1. Los atributos se acceden por getters y setters.
2. Los setters validan y devuelven `$this`.
3. Las operaciones críticas van en `DB::transaction`.
4. Nunca exponer contraseñas ni números de tarjeta (`$hidden`).
5. Las asociaciones del diagrama se definen en ambas clases.

## Vistas
1. Todas son Blade y extienden `layouts.app` (usuario) o `layouts.admin` (administrador).
2. Nunca abrir y cerrar `<?php ?>` dentro de una vista.
3. Las vistas del admin no se comparten con las del usuario final.
4. Los textos van con `__('archivo.clave')`, nunca escritos directamente.

## Base de datos
1. Todo cambio de esquema va en una migración; no se edita una migración ya subida.
2. Los datos de prueba van en seeders.

## Principios
DRY y ETC: si una lógica se repite dos veces, se extrae a un método, componente Blade o trait.
-----------------------------------------

# Guía de estilo: Laravel Pint

Usamos **Laravel Pint** (ya incluido en `composer.json`) con el preset `laravel`.

## Uso
```bash
# Revisar sin modificar
./vendor/bin/pint --test
# Corregir automáticamente
./vendor/bin/pint
# Solo los archivos modificados
./vendor/bin/pint --dirty
```

## Reglas de uso
1. Ejecutar `./vendor/bin/pint --dirty` antes de cada commit.
2. Un PR con `pint --test` fallando no se aprueba.
3. Indentación de 4 espacios y fin de línea LF (definido en `.editorconfig`).
4. Nombres: clases `PascalCase`, métodos y variables `camelCase`, tablas y columnas `snake_case`, rutas en español y minúsculas con guiones (`/formas-de-pago`).
5. Todo archivo PHP y Blade inicia con un comentario de autor:
```php
/**
 * Autor: Nombre Apellido
 * Descripción: qué hace este archivo.
 */
```


-------------------------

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
