 Práctica No. 3 — Uso de Volúmenes en Docker para la Conservación de Datos en PostgreSQL

1. Título

Aplicación de volúmenes Docker como estrategia para asegurar la continuidad de datos en contenedores con PostgreSQL
 2. Tiempo de duración

90 minutos aproximadamente

 3. Fundamentos

Docker es una plataforma de virtualización ligera que permite empaquetar, distribuir y ejecutar aplicaciones dentro de unidades aisladas llamadas contenedores. A diferencia de las máquinas virtuales tradicionales, los contenedores comparten el núcleo del sistema operativo anfitrión, lo que los hace significativamente más eficientes en cuanto a consumo de recursos (Merkel, 2014). Gracias a esta característica, Docker se ha convertido en una herramienta fundamental en el desarrollo moderno de software, especialmente en entornos de integración continua y despliegue automatizado.

Uno de los conceptos más importantes al trabajar con Docker es entender el comportamiento del sistema de archivos de los contenedores. Por defecto, cada contenedor cuenta con una capa de escritura temporal que desaparece en el momento en que el contenedor es eliminado. Esto significa que cualquier dato generado durante la ejecución del contenedor, ya sea un archivo de configuración, un log o registros de una base de datos, se pierde de manera permanente al eliminar el contenedor (Docker Inc., 2023). Esta propiedad se conoce como almacenamiento efímero.

Para contrarrestar esta limitación, Docker introduce el concepto de volumen, un mecanismo de almacenamiento externo gestionado directamente por el motor de Docker. Los volúmenes se almacenan fuera del sistema de archivos del contenedor, en una ruta del sistema anfitrión, típicamente `/var/lib/docker/volumes/` en sistemas Linux (Turnbull, 2016). Al asociar un volumen a un contenedor, los datos escritos en la ruta de montaje son redirigidos hacia el volumen, garantizando que persistan incluso cuando el contenedor es detenido o eliminado.


Figura 1-1. Comparación entre contenedor con y sin volumen Docker.

PostgreSQL es uno de los sistemas gestores de bases de datos relacionales de código abierto más robustos y utilizados en el mundo. Ofrece soporte completo a transacciones ACID, claves foráneas, subconsultas, disparadores y procedimientos almacenados, cumpliendo con el estándar SQL de manera avanzada (The PostgreSQL Global Development Group, 2024). Su arquitectura orientada a la extensibilidad lo convierte en una solución confiable tanto para proyectos pequeños como para aplicaciones empresariales de alta demanda.

Cuando PostgreSQL se ejecuta dentro de Docker, el motor guarda sus datos en el directorio denominado `PGDATA`, que en la imagen oficial corresponde a `/var/lib/postgresql`. Si no se monta un volumen en esta ruta, todos los datos de la base de datos desaparecen al eliminar el contenedor. En cambio, si se enlaza un volumen externo, la información queda protegida y disponible para cualquier contenedor futuro que utilice el mismo volumen (Docker Hub, 2024).


Figura 1-2. Arquitectura de PostgreSQL conectado a un volumen Docker.

A partir de la versión 18 de la imagen oficial de PostgreSQL en Docker Hub, el directorio de datos adoptó una estructura interna diferente, compatible con `pg_ctlcluster`, utilizando subdirectorios versionados para facilitar actualizaciones con `pg_upgrade`. Esto obliga a que el volumen se monte en `/var/lib/postgresql` y no en el subdirectorio `/var/lib/postgresql/data` como se hacía en versiones anteriores (Docker Hub, 2024). Ignorar este cambio genera errores de inicialización que impiden levantar el contenedor correctamente.

Comprender la diferencia entre almacenamiento efímero y almacenamiento persistente en Docker es fundamental para cualquier arquitectura de producción donde la pérdida de datos no es aceptable (Raj, Raman & Subramanian, 2015).

 4. Conocimientos previos

Para llevar a cabo esta práctica el estudiante necesita tener dominio de los siguientes temas:

- Operación básica de la terminal en Linux, Windows (WSL) o macOS
- Conceptos fundamentales de Docker: imágenes, contenedores y puertos
- Comandos esenciales de Docker: `run`, `ps`, `stop`, `rm`, `logs`, `volume`
- Nociones de bases de datos relacionales: tablas, registros y sentencias SQL
- Uso del cliente `psql` o alguna herramienta gráfica de administración de bases de datos

 5. Objetivos a alcanzar

- Demostrar experimentalmente la pérdida de datos en contenedores Docker sin volúmenes asociados
- Crear y administrar volúmenes Docker para garantizar la persistencia de la información
- Desplegar un contenedor PostgreSQL vinculado a un volumen de almacenamiento externo
- Crear bases de datos, tablas e insertar registros utilizando el cliente `psql`
- Verificar que los datos se conservan tras eliminar y volver a crear el contenedor

 6. Equipo necesario

- Computador con sistema operativo Linux, Windows (WSL) o macOS
- Acceso a internet
- Docker versión 20.x o superior instalado
- Cliente PostgreSQL (`psql`) o herramienta gráfica equivalente (DataGrip, TablePlus, pgAdmin)
- Terminal de comandos disponible

 7. Material de apoyo

- Documentación oficial de Docker Volumes: https://docs.docker.com/storage/volumes/
- Documentación oficial de PostgreSQL: https://www.postgresql.org/docs/
- Imagen oficial de PostgreSQL en Docker Hub: https://hub.docker.com/_/postgres
- Guía de la asignatura
- Cheat sheet de comandos Linux

 8. Procedimiento

Parte 1: Ejecución de PostgreSQL sin volumen de respaldo

Paso 1: Levantar el contenedor `server_db1` sin ningún volumen asociado.

```bash
docker run --name server_db1 \
  -e POSTGRES_PASSWORD=1234 \
  -p 5432:5432 \
  -d postgres
```

Paso 2: Conectarse al contenedor mediante el cliente `psql`.

```bash
psql -h localhost -U postgres
```

Paso 3: Crear la base de datos de prueba llamada `test`.

```sql
CREATE DATABASE test;
```

Paso 4: Acceder a la base de datos `test` y crear la tabla `customer`.

```sql
\c test

CREATE TABLE customer (
    id SERIAL PRIMARY KEY,
    fullname VARCHAR(100),
    status VARCHAR(50)
);
```

Paso 5: Introducir un registro de prueba en la tabla.

```sql
INSERT INTO customer (fullname, status)
VALUES ('Jose Gutierrez', 'activo');
```

Paso 6: Consultar los datos almacenados para confirmar la inserción.

```sql
SELECT * FROM customer;
```

Respuesta del sistema:

```
 id |    fullname    | status 
----+----------------+--------
  1 | Jose Gutierrez | activo
```

Paso 7: Salir de `psql`, detener y eliminar el contenedor.

```bash
\q
docker stop server_db1
docker rm server_db1
```

Paso 8: Recrear el contenedor con exactamente la misma configuración.

```bash
docker run --name server_db1 \
  -e POSTGRES_PASSWORD=1234 \
  -p 5432:5432 \
  -d postgres
```

Paso 9: Conectarse nuevamente y verificar que la base de datos ya no existe.

```bash
psql -h localhost -U postgres
\l
```

Resultado: La base de datos `test` no figura en el listado. Todos los datos fueron eliminados junto con el contenedor, confirmando que sin volúmenes no existe persistencia (Docker Inc., 2023).

```bash
\q
docker stop server_db1
docker rm server_db1
```

Parte 2: Ejecución de PostgreSQL con volumen persistente

Paso 10: Eliminar el volumen previo si existe y crear uno nuevo llamado `pgdata`.

```bash
docker volume rm pgdata 2>/dev/null
docker volume create pgdata
```

Paso 11: Crear el contenedor `server_db2` enlazado al volumen `pgdata`, montado en `/var/lib/postgresql` según los requerimientos de PostgreSQL 18+ (Docker Hub, 2024).

```bash
docker run --name server_db2 \
  -e POSTGRES_PASSWORD=1234 \
  -p 5432:5432 \
  -v pgdata:/var/lib/postgresql \
  -d postgres
```

Paso 12: Conectarse al motor y crear la base de datos `test`.

```sql
psql -h localhost -U postgres
CREATE DATABASE test;
\c test
```

Paso 13: Crear la tabla `customer` dentro de la base de datos.

```sql
CREATE TABLE customer (
    id SERIAL PRIMARY KEY,
    fullname VARCHAR(100),
    status VARCHAR(50)
);
```

Paso 14: Insertar un registro de ejemplo.

```sql
INSERT INTO customer (fullname, status)
VALUES ('Jose Gutierrez', 'activo');
```

Paso 15: Verificar que el registro fue almacenado correctamente.

```sql
SELECT * FROM customer;
```

Respuesta del sistema:

```
 id |    fullname    | status 
----+----------------+--------
  1 | Jose Gutierrez | activo
```

Paso 16: Salir de `psql`, detener y eliminar el contenedor sin tocar el volumen.

```bash
\q
docker stop server_db2
docker rm server_db2
```

Paso 17: Recrear el contenedor referenciando el mismo volumen `pgdata`.

```bash
docker run --name server_db2 \
  -e POSTGRES_PASSWORD=1234 \
  -p 5432:5432 \
  -v pgdata:/var/lib/postgresql \
  -d postgres
```

Paso 18: Conectarse y verificar que los datos se conservaron tras la recreación del contenedor.

```sql
psql -h localhost -U postgres
\l
\c test
SELECT * FROM customer;
```

Respuesta del sistema:

```
 id |    fullname    | status 
----+----------------+--------
  1 | Jose Gutierrez | activo
```

```bash
\q
```

Nota: Error de compatibilidad en PostgreSQL 18+

Al montar el volumen en `/var/lib/postgresql/data` el motor genera el siguiente mensaje:

```
Error: in 18+, these Docker images are configured to store database data in a
format which is compatible with "pg_ctlcluster"...
```

Solución: cambiar el punto de montaje del volumen:

-v pgdata:/var/lib/postgresql/data

-v pgdata:/var/lib/postgresql


 9. Resultados esperados

Al concluir la práctica se espera haber obtenido los siguientes resultados:

Escenario sin volumen: Al eliminar el contenedor `server_db1` se comprobó que la base de datos `test` y todos sus registros desaparecieron por completo. Al recrear el contenedor con la misma imagen, PostgreSQL inició con una instancia totalmente vacía, sin rastro de la información previamente ingresada. Esto evidencia que los contenedores sin volúmenes no ofrecen ningún tipo de persistencia de datos (Docker Inc., 2023).

Escenario con volumen: Al eliminar el contenedor `server_db2` y recrearlo apuntando al mismo volumen `pgdata`, la base de datos `test`, la tabla `customer` y el registro de Jose Gutierrez permanecieron intactos y completamente accesibles. Esto demuestra que los volúmenes Docker desacoplan los datos del ciclo de vida del contenedor, garantizando su durabilidad (Turnbull, 2016).

Adicionalmente, se identificó y solucionó el error de compatibilidad de PostgreSQL 18+ relacionado con la ruta de montaje del volumen, ajustando el punto de montaje de `/var/lib/postgresql/data` a `/var/lib/postgresql` (Docker Hub, 2024).

Como conclusión, la práctica permitió comprender la distinción crítica entre almacenamiento transitorio y almacenamiento persistente en Docker, así como establecer la configuración adecuada para desplegar bases de datos confiables en entornos basados en contenedores.

 10. Bibliografía

- Date, C. J. (2011). *An Introduction to Database Systems* (8.ª ed.). Addison-Wesley.

- Docker Inc. (2023). *Use volumes*. Docker Documentation. https://docs.docker.com/storage/volumes/

- Docker Hub. (2024). *postgres — Official Image*. https://hub.docker.com/_/postgres

- Merkel, D. (2014). Docker: Lightweight Linux containers for consistent development and deployment. *Linux Journal*, *2014*(239), 2.

- Raj, P., Raman, A., & Subramanian, D. (2015). *Architectural Patterns: Uncover essential patterns in the most indispensable realm of enterprise architecture*. Packt Publishing.

- The PostgreSQL Global Development Group. (2024). *PostgreSQL 16 Documentation*. https://www.postgresql.org/docs/16/

- Turnbull, J. (2016). *The Docker Book: Containerization is the new virtualization* (v1.9.1). James Turnbull.
