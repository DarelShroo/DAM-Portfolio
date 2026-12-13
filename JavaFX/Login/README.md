# Login
 Inicio de sesión con JavaFX usando el patrón de diseño MVC

## Notas de seguridad

⚠️ **Seguridad:** este ejercicio guarda las contraseñas como hash **MD5** sin *salt* (`FileAuthService`) en `users.csv`, tal como pedía la práctica. MD5 no es adecuado para contraseñas: en un proyecto real usa bcrypt, scrypt o Argon2. El repositorio original era un *fork* de `dam-dad/Login` (plantilla del profesor); se conservan también sus commits y autores.
