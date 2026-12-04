# Final de Visualización de la Información

Trabajo final de Visualización de la Información (ITBA, segundo cuatrimestre de 2021). A partir de los datos oficiales de
mesas escrutadas de las elecciones 2021
([MESAS_ESCRUTADAS_Cierre.zip](https://telegramas.resultados.gob.ar/MESAS_ESCRUTADAS_Cierre.zip)) se diseñó una base
PostgreSQL normalizada y una API JSON en Express y TypeScript para consultarlos, con dos visualizaciones de ejemplo
hechas con D3.js y Vega-Lite.

Autores: [@gbarbieripederiva](https://github.com/gbarbieripederiva), Agustín Roca
([@AgustinRoca](https://github.com/AgustinRoca)) y [@JoacoGDR](https://github.com/JoacoGDR). Este repositorio es un fork
de [gbarbieripederiva/final-infovis](https://github.com/gbarbieripederiva/final-infovis).

**Estado:** trabajo práctico terminado, sin mantenimiento.

## Estructura

| Ruta | Contenido |
| --- | --- |
| `src/index.ts` | Servidor Express: la API en `/api` y los archivos estáticos de `src/public` |
| `src/routes/`, `src/database/` | Rutas de la API y consultas a PostgreSQL (`ts-postgres`) |
| `src/public/` | Página de inicio y ejemplos (`examples/firstExample`, `examples/secondExample`) |
| `openapi.yaml` | Especificación OpenAPI de la API; `npm start` la convierte en `src/public/docs/index.html` |
| `documentation/` | Colección de Postman |
| `initDatabase/` | Scripts para bajar los datos, levantar PostgreSQL en Docker y cargar las tablas |
| `initDatabase/scripts/dump.zip` | `pg_dump` (PostgreSQL 13) de la base ya cargada y normalizada |
| `base_structure_diagram.jpeg` | Diagrama de la base normalizada |

## Requisitos

- Node.js 16 o superior y npm
- Docker y el cliente `psql`
- `bash`, `wget` y `unzip` para los scripts de `initDatabase`

## Inicializar la base de datos

Dentro de `initDatabase`, copiar `envVars.example` a `envVars` y editar los valores si hace falta:

```bash
export PGUSER=username
export PGPASSWORD=password
export DBNAME=postgres
export DBPORT=5432
```

Luego correr, en orden:

```bash
./getData.sh
./createDockerPostgres.sh
./psql.runscript.sh ./scripts/createTables.sql
./copyDataCSV.sh
./psql.runscript.sh ./scripts/posInsertProcess.sql
```

En lugar de bajar y procesar los datos, se puede restaurar el volcado de la base ya normalizada (unos 500 MB
descomprimido; sus tablas pertenecen al rol `username`, el valor por defecto de `PGUSER`):

```bash
./createDockerPostgres.sh
unzip scripts/dump.zip -d ..      # crea scripts/dump.sql
./psql.runscript.sh ./scripts/dump.sql
```

Para apagar la base:

```bash
./stopDockerPostgres.sh
```

## Configuración

La aplicación lee `config.env` en la raíz del proyecto (ignorado por git) y, para lo que falte, `default.config.env`,
que coincide con los valores de `envVars.example`:

```
PORT=8080
DB_HOST=localhost
DB_DATABASE=postgres
DB_USER=username
DB_PASSWORD=password
DB_PORT=5432
```

## Cómo correrlo

En la raíz del proyecto:

```bash
npm ci
npm run dev     # desarrollo, con nodemon
npm start       # genera la documentación y arranca el servidor
```

Luego abrir `http://localhost:8080`. `npm run typecheck` verifica los tipos sin arrancar el servidor.

## Licencia

El repositorio no tiene licencia.
