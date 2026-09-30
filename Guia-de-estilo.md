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