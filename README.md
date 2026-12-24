# Clon de publicaciones cortas

Ejercicio Ruby on Rails para crear, consultar, editar, buscar y eliminar publicaciones cortas.

## Funcionalidades

- CRUD de publicaciones y búsqueda por nombre de usuario.
- Paginación mediante Pagy y búsqueda PostgreSQL con pg_search.
- Datos ficticios mediante Faker.

## Instalación local

Requiere Ruby 3.2.2, Bundler y PostgreSQL. Use las versiones declaradas en `Gemfile.lock` para reproducir el ejercicio. Las versiones originales del framework y sus dependencias deben revisarse y actualizarse antes de un uso productivo.

1. Clone el repositorio e ingrese a su directorio.
2. Configure PostgreSQL con un usuario local no administrador, autorizado a crear sus bases de desarrollo y pruebas. Use las variables de entorno `PGHOST`, `PGUSER` y, si corresponde, `PGPASSWORD` de forma privada. No guarde credenciales en el repositorio.
3. Trabaje con bases nuevas y separadas de producción. Si existían datos previamente, respáldelos y migre explícitamente solo los datos de esta aplicación.

```bash
unset DATABASE_URL
bundle install
bin/rails db:prepare
# Los datos de muestra se cargan al preparar una base nueva.

bin/rails server
```

Abra http://localhost:3000.

Este ejercicio no implementa cuentas de usuario ni autorización sobre las publicaciones. No debe exponerse públicamente como servicio multiusuario.

## Pruebas

```bash
unset DATABASE_URL
bin/rails test
```

La configuración de pruebas utiliza una base `clon_twitter_test` independiente; si necesita una URL alternativa, use `TEST_DATABASE_URL` únicamente para una base de pruebas descartable.

## Producción

Configure `DATABASE_URL` y las credenciales de Rails mediante el mecanismo de secretos del entorno. No utilice las bases de demostración ni ejecute las pruebas contra datos reales. Revise las dependencias, autenticación, autorización y configuración del despliegue antes de publicar.

