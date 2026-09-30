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
