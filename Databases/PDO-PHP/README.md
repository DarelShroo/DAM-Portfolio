# PDO-PHP

CRUD en PHP con PDO sobre la base de datos `bdhoteles` (alta, baja, modificación y listado de habitaciones, procedimientos almacenados). Es el mismo modelo de datos que `Databases/Proyecto-JDBC`.

**Tecnologías:** PHP, PDO, MySQL

## Cómo ejecutarlo

Servir la carpeta con PHP (por ejemplo `php -S localhost:8000`) contra un MySQL local con la base de datos `bdhoteles`.

## Notas

⚠️ `conexionBD.php` contiene credenciales de MySQL **locales de desarrollo** escritas en el código. Úsalo solo en local; para un despliegue real, mueve la configuración a variables de entorno.

## Origen

Migrado desde [https://github.com/DarelShroo/PDO-PHP](https://github.com/DarelShroo/PDO-PHP) conservando el historial completo (5 commits, 2021-10 → 2021-10).
