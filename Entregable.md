Entregable # 1 – Arquitectura MVC

1.	Logo equipo
 

<img width="616" height="616" alt="image" src="https://github.com/user-attachments/assets/9d32c848-3fbe-482c-a37b-f7e3d1f58b18" />




.
2.	Modelo verbal definitivo
El proyecto consiste en la realización de una tienda virtual acerca de artículos y componentes tecnológicos. El alcance del proyecto abarca el desarrollo de una plataforma web transaccional que gestiona todo el ciclo de compra de los usuarios, incluyendo el registro y autenticación del usuario, la navegación de un catálogo estructurado por Categorías, la administración del Carrito de compras, y la validación y ejecución de transacciones mediante diferentes Formas de pago para generar un Pedido.

El actor principal es el Cliente/Usuario, quien navega, compara, arma su carrito y realiza pedidos. Un actor secundario implícito es el Sistema, encargado de actualizar el stock de los productos, gestionar el estado de los pedidos e incorporar nuevas categorías. 

Beneficio de la propuesta: La propuesta presenta un beneficio dual: por un lado, facilita la adquisición de productos tecnológicos de forma rápida y segura; por otro, resuelve el problema común de la incertidumbre técnica del cliente al comprar partes de hardware, brindándole herramientas automatizadas de comparación y verificación de compatibilidad antes de finalizar su compra. 



3.	Diagrama de clases
 

Diagrama de clases del dominio (modelos Eloquent), la capa de servicios y la
inversión de dependencias de los reportes. Escrito en **Mermaid**: GitHub lo
renderiza automáticamente al abrir este archivo.

> Notación: `+` público · `-` privado · `<<interface>>` interfaz ·
> flecha con rombo (composición/agregación) para relaciones Eloquent ·
> flecha punteada (`..>`) para dependencias de uso · triángulo (`..|>`)
> para implementación de interfaz.

---

## 1. Modelos de dominio y sus relaciones

```mermaid
classDiagram
    class User {
        +int id
        +string name
        +string email
        +string telefono
        +string password
        +string rol
        +esAdministrador() bool
        +esUsuario() bool
        +iniciarSesion(email, password) bool
        +cerrarSesion() void
        +actualizarPerfil(datos) bool
        +cambiarContrasena(nueva) bool
        +carritoActivo() Cart
    }

    class Category {
        +int id
        +string nombre
        +string slug
        +string grupo
        +string descripcion
        +asociarProducto(Product) bool
        +mostrarDetallesCategoria() array
    }

    class Product {
        +int id
        +string nombre
        +string marca
        +string modelo
        +float precio
        +int stock
        +bool es_vendible
        +array especificaciones
        +reducirStock(cantidad) bool
        +aumentarStock(cantidad) bool
        +estaDisponible() bool
        +getCategorySlug() string
        +getEspecificacion(campo) mixed
    }

    class Cart {
        +int id
        +datetime fechaCreacion
        +string estado
        +agregarProducto(Product, cantidad) bool
        +removerProducto(Product) bool
        +calcularSubtotal() float
        +vaciarCarrito() void
        +activoPara(User)$ Cart
    }

    class CartItem {
        +int id
        +int cantidad
        +float precio_unitario
        +calcularSubtotal() float
        +getNombreProducto() string
    }

    class Order {
        +int id
        +datetime fecha
        +string estado
        +float total
        +procesarPedido() bool
        +actualizarEstado(estado) bool
        +cancelarPedido() bool
        +generarFactura() array
        +getNumeroFactura() string
    }

    class OrderItem {
        +int id
        +string nombre_producto
        +int cantidad
        +float precio_unitario
        +float subtotal
        +getSubtotal() float
    }

    class PaymentMethod {
        +int id
        +string tipo
        +string numero_tarjeta
        +string titular
        +validarMetodoPago() bool
        +procesarTransaccion(monto) bool
        +numeroEnmascarado() string
        +etiqueta() string
    }

    class ProductComparator {
        +int id
        +string nombre
        +agregarAlComparador(Product) void
        +removerDelComparador(Product) void
        +generarCuadroComparativo() Collection
        +verificarArmado() array
        +estimarConsumo() array
        +paraUsuario(User)$ ProductComparator
        +vaciar() void
    }

    class ComponentCompatibility {
        +int id
        +evaluar(Product, Product) array
        +evaluarCompatibilidad(Product, Product) bool
        +obtenerRazonIncompatibilidad(Product, Product) string
    }

    User "1" --> "*" Cart : tiene
    User "1" --> "*" Order : realiza
    User "1" --> "*" PaymentMethod : registra
    User "1" --> "1" ProductComparator : posee

    Category "1" --> "*" Product : agrupa

    Cart "1" *-- "*" CartItem : contiene
    CartItem "*" --> "1" Product : referencia

    Order "1" *-- "*" OrderItem : contiene
    OrderItem "*" --> "1" Product : referencia
    Order "*" --> "1" PaymentMethod : se paga con
    Order "1" --> "1" Cart : origen

    ProductComparator "*" --> "*" Product : compara
    ProductComparator "1" --> "*" ComponentCompatibility : verifica
    ComponentCompatibility ..> Product : evalúa
```

---

## 2. Capa de servicios (lógica de negocio)

```mermaid
classDiagram
    class ProductComparisonService {
        +comparar(Product a, Product b) array
        +compararDatos(slug, a, b) array
        -veredicto(...) array
    }

    class CompatibilityService {
        +evaluar(Product, Product) array
        +evaluarEspecificaciones(slugA, a, slugB, b) array
        +estimarConsumo(cpu, gpu, fuente) array
        -reglas() array
    }

    class PerformanceScoreService {
        +indice(Product) float
        +desglose(Product) array
        +comparar(Product, Product) array
        -normalizar(valor, min, max, dir) float
    }

    class PcBuilderService {
        +SLOTS$ array
        +opciones() array
        +evaluar(seleccion) array
        +cargarSeleccion(ids) array
        -pares(seleccion) array
        -consumo(seleccion) array
    }

    class WeatherService {
        +medellin() array
        -descripcion(code) string
    }

    ProductComparisonService ..> Product : lee specs
    CompatibilityService ..> Product : lee specs
    PerformanceScoreService ..> Product : puntúa specs
    PcBuilderService ..> CompatibilityService : usa
    PcBuilderService ..> Product : arma
    ProductComparator ..> CompatibilityService : usa
    ProductComparator ..> PerformanceScoreService : usa
    ComponentCompatibility ..> CompatibilityService : delega
```

---

## 3. Inversión de dependencias — generación de reportes

```mermaid
classDiagram
    class ReportGenerator {
        <<interface>>
        +generar(Collection productos) Response
        +formato() string
    }

    class CsvReportGenerator {
        +generar(Collection) Response
        +formato() string
    }

    class PdfReportGenerator {
        +generar(Collection) Response
        +formato() string
    }

    class ReportController {
        +download(formato) Response
        -resolverGenerador(formato) ReportGenerator
    }

    ReportGenerator <|.. CsvReportGenerator : implementa
    ReportGenerator <|.. PdfReportGenerator : implementa
    ReportController ..> ReportGenerator : depende de la interfaz
```

---

## Notas de diseño

- **Modelos (capa de datos):** cada clase del diagrama corresponde a una tabla
  Eloquent. Exponen getters/setters explícitos y las operaciones del dominio
  (p. ej. `Cart::agregarProducto()`, `Order::procesarPedido()`).
- **Servicios (capa de negocio):** concentran la lógica que no pertenece a un
  único modelo: comparación, compatibilidad, índice de rendimiento, armador de
  PC y consumo del servicio de clima externo.
- **Inversión de dependencias:** `ReportController` depende de la **interfaz**
  `ReportGenerator`, no de una implementación concreta. En tiempo de ejecución
  se resuelve `CsvReportGenerator` o `PdfReportGenerator`.
- Las relaciones `*--` (composición) marcan que los `Items` no existen sin su
  `Cart`/`Order` contenedor; las relaciones `-->` son asociaciones normales.


4.	Diagrama de arquitectura

 
<img width="921" height="406" alt="image" src="https://github.com/user-attachments/assets/ffb23fef-e0e2-41ce-ad5c-2b418bddd209" />

5.	Implementación en Laravel

Instrucciones para el arquitecto (un integrante del equipo será el arquitecto):

# Reglas de programación

Si un push no cumple estas reglas, se remite a esta página y el arquitecto puede revertirlo.

## Git
1. Prohibido hacer commit directo a main; se trabaja en feature/*, bugfix/* o refactor/*.
2. Todo cambio entra por Pull Request revisado por el arquitecto.
3. Mensajes de commit con prefijo: feat:, fix:, docs:, refactor:, test:.

## Rutas
1. Toda ruta apunta a un método de controlador, nunca a un closure con lógica.
2. Las rutas del administrador van bajo /admin/* con el middleware admin.
3. Toda ruta lleva ->name(), y las vistas usan route(), nunca URLs escritas a mano.

## Controladores
1. Nunca usar echo, dd() ni var_dump().
2. Validar con $request->validate() o un FormRequest.
3. Sin lógica de negocio: se delega al modelo (por ejemplo Order::procesarPedido()).
4. Los controladores del admin son distintos a los del usuario final.

## Modelos
1. Los atributos se acceden por getters y setters.
2. Los setters validan y devuelven $this.
3. Las operaciones críticas van en DB::transaction.
4. Nunca exponer contraseñas ni números de tarjeta ($hidden).
5. Las asociaciones del diagrama se definen en ambas clases.

## Vistas
1. Todas son Blade y extienden layouts.app (usuario) o layouts.admin (administrador).
2. Nunca abrir y cerrar <?php ?> dentro de una vista.
3. Las vistas del admin no se comparten con las del usuario final.
4. Los textos van con __('archivo.clave'), nunca escritos directamente.

## Base de datos
1. Todo cambio de esquema va en una migración; no se edita una migración ya subida.
2. Los datos de prueba van en seeders.

## Principios
DRY y ETC: si una lógica se repite dos veces, se extrae a un método, componente Blade o trait.

Reglas de programación:

# Guía de estilo: Laravel Pint

Usamos *Laravel Pint* (ya incluido en composer.json) con el preset laravel.

## Uso
bash
# Revisar sin modificar
./vendor/bin/pint --test
# Corregir automáticamente
./vendor/bin/pint
# Solo los archivos modificados
./vendor/bin/pint --dirty


## Reglas de uso
1. Ejecutar ./vendor/bin/pint --dirty antes de cada commit.
2. Un PR con pint --test fallando no se aprueba.
3. Indentación de 4 espacios y fin de línea LF (definido en .editorconfig).
4. Nombres: clases PascalCase, métodos y variables camelCase, tablas y columnas snake_case, rutas en español y minúsculas con guiones (/formas-de-pago).
5. Todo archivo PHP y Blade inicia con un comentario de autor:
php
/**
 * Autor: Nombre Apellido
 * Descripción: qué hace este archivo.
 */




# Funcionalidades interesantes

| # | Funcionalidad | Archivo | Línea de inicio |
|---|---|---|---|
| 1 | Búsqueda de productos por nombre | app/Http/Controllers/ProductController.php | 20 |
| 2 | Comparador con cuadro comparativo | app/Models/ProductComparator.php | 36 (generarCuadroComparativo) |
| 3 | Verificador de compatibilidad entre componentes | app/Models/ComponentCompatibility.php | 18 (evaluarCompatibilidad); ProductComparator.php 54 (verificarArmado) |
| 4 | Procesamiento de pedido y factura | app/Models/Order.php | 124 (procesarPedido), 190 (cancelarPedido), 214 (generarFactura) |
| Extra | Validación de tarjeta con algoritmo de Luhn | app/Models/PaymentMethod.php | 131 (validarLuhn) |

## Descripción
1. *Búsqueda:* filtra el catálogo por coincidencia parcial en el nombre (buscar).
2. *Comparador:* cada usuario tiene su comparador y ve precio, stock y disponibilidad lado a lado.
3. *Compatibilidad:* evalúa cada par de productos. Dos del mismo tipo no son compatibles; existe una matriz de reglas manuales en product_compatibilities, y si no hay regla se asume compatibilidad dentro de la misma categoría.
4. *Pedido:* valida stock, cobra, descuenta inventario, marca el pedido como pagado y vacía el carrito en una transacción. Al cancelar un pedido pagado se devuelve el stock.

> Verifiquen los números de línea después de aplicar los cambios de Pint o los headers de autor, porque las líneas se desplazan.


Instrucciones de entrega para el arquitecto:

•	Suba el proyecto a la cuenta que se le brindó en GCP.
•	Comparta el link del repositorio y de la ruta de la instancia GCP con el docente (al correo del docente) antes de la fecha de finalización de entrega. 


Enlace GitHub: https://github.com/myripyesid/techgate/wiki
Enlace GCP: ______________________________________
