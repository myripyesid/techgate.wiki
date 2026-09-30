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