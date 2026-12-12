# Laboratorio de bases de datos con Docker Compose

En esta práctica verificarás Docker, descargarás imágenes, iniciarás uno o varios motores y comprobarás sus conexiones. Los ejemplos usan Windows con PowerShell.

MicroCliente utiliza **SQL Server** y MicroPedidos utiliza **MySQL**. PostgreSQL y MongoDB están disponibles para otras prácticas. Puedes iniciar únicamente los motores que necesites.

## 1. Conceptos básicos

| Concepto | Qué significa | Ejemplo |
|---|---|---|
| Docker Desktop | Aplicación que administra el entorno Docker en tu equipo. | En Windows inicia el motor para ejecutar contenedores Linux. |
| Docker Engine | Motor que descarga imágenes, crea contenedores y ejecuta sus procesos. | Ejecuta SQL Server en un contenedor. |
| Imagen | Paquete con el programa y sus dependencias. La etiqueta identifica una versión o variante. | `mysql:8.0.26`. |
| Registro de imágenes | Servicio desde el que se descargan imágenes. | `mcr.microsoft.com` para SQL Server. |
| Contenedor | Instancia de una imagen con su propia configuración, red y estado. | `database-mysql`. |
| Docker Compose | Herramienta que administra los servicios definidos en un YAML. | [docker-compose-databases.yml](docker-compose-databases.yml). |
| Servicio de Compose | Nombre de una configuración dentro del YAML. | `service-sqlserver` define el contenedor `database-sql`. |

La secuencia es **descargar la imagen → crear el contenedor → iniciar el motor → comprobar la conexión**. Una imagen puede estar guardada aunque todavía no exista un contenedor. Puedes volver a iniciar un contenedor detenido con su configuración actual.

## 2. Verificar la instalación

Abre Docker Desktop, espera a que el motor esté en ejecución y abre PowerShell.

### Comprobar el cliente y el motor

```powershell
docker version
docker info --format '{{.OSType}}'
```

Busca `Client` y `Server` en la salida de `docker version`. La sección `Server` confirma que el cliente logró comunicarse con el motor. El segundo comando debe mostrar `linux`.

- Si PowerShell indica que `docker` no se reconoce, revisa la instalación y abre una nueva terminal.
- Si aparece `Client` seguido de un error de conexión, verifica que Docker Desktop haya terminado de iniciar.

### Comprobar Compose

```powershell
docker compose version
```

La guía usa `docker compose`, con espacio. Si tu instalación también ofrece `docker-compose`, compruébalo con `docker-compose version` y usa los ejemplos equivalentes.

### Ejecutar un contenedor de prueba

```powershell
docker run --rm hello-world
```

El mensaje `Hello from Docker!` confirma que el motor pudo ejecutar un contenedor. Si faltaba la imagen, Docker la descargó primero. `--rm` elimina el contenedor de prueba al terminar y la imagen queda disponible localmente.

## 3. Comandos básicos

| Comando | Qué muestra |
|---|---|
| `docker image ls` o `docker images` | Imágenes guardadas en el equipo. |
| `docker ps` | Contenedores en ejecución. |
| `docker ps -a` | Todos los contenedores, incluidos los detenidos. |
| `docker logs --tail 50 database-sql` | Las últimas 50 líneas de un contenedor de SQL Server que ya existe. |
| `docker logs -f database-sql` | Los logs en tiempo real. `Ctrl+C` termina el seguimiento y el contenedor sigue activo. |
| `docker network ls` | Redes de Docker. |
| `docker network inspect netappdistri` | Detalles de la red y sus contenedores, una vez que exista. |

En `docker ps`, **NAMES** identifica el contenedor, **IMAGE** indica la imagen utilizada, **STATUS** muestra su estado y **PORTS** muestra las publicaciones. Por ejemplo, `1434->1433/tcp` dirige el puerto `1434` de tu equipo al `1433` del contenedor.

Si `docker ps` solo muestra encabezados, no hay contenedores activos. Si acabas de iniciar un motor, búscalo en `docker ps -a`. El estado `Exited` indica que el proceso terminó y puedes usar sus logs para investigar.

## 4. Arquitectura del laboratorio

```mermaid
flowchart LR
    subgraph host["Equipo del estudiante"]
        client["Cliente de bases de datos en Windows"]
    end
    subgraph network["Docker · red netappdistri"]
        mc["MicroCliente"]
        mp["MicroPedidos API y worker"]
        sql["database-sql · SQL Server"]
        mysql["database-mysql · MySQL"]
        pg["database-postgres · PostgreSQL"]
        mongo["database-mongo · MongoDB"]
        mc -->|"database-sql:1433"| sql
        mp -->|"database-mysql:3306"| mysql
    end
    client -->|"localhost:1434 → 1433"| sql
    client -->|"localhost:3307 → 3306"| mysql
    client -->|"localhost:5434 → 5432"| pg
    client -->|"localhost:27018 → 27017"| mongo
```

El diagrama muestra la topología cuando los componentes correspondientes están activos. Este YAML levanta los motores de datos. Las aplicaciones se administran mediante su propio Compose.

Desde Windows usa `localhost` y el puerto publicado. Desde otro contenedor en `netappdistri` usa el nombre del contenedor destino y el puerto interno. Dentro de un contenedor, `localhost` identifica a ese mismo contenedor.

## 5. Estructura del YAML

| Campo | Función |
|---|---|
| `services` | Agrupa los cuatro motores. |
| `image` | Selecciona una imagen ya construida y su etiqueta. |
| `container_name` | Fija el nombre que aparece en `docker ps`. |
| `environment` | Configura valores iniciales, como las credenciales y la aceptación de licencia de SQL Server. |
| `ports` | Publica puertos con el formato `puerto_del_equipo:puerto_del_contenedor`. |
| `restart: no` | El contenedor no se reinicia automáticamente si termina su proceso. |
| `networks` | Conecta los servicios a la red Docker `netappdistri`. La clave del YAML es `net-app-distri`. |

Compose moderno puede advertir que `version: "3.8"` es obsoleta. Puedes continuar si la validación reconoce los servicios.

| Servicio para Compose | Contenedor | Imagen | Desde Windows | Desde Docker |
|---|---|---|---|---|
| `service-mysql` | `database-mysql` | `mysql:8.0.26` | `localhost:3307` | `database-mysql:3306` |
| `service-sqlserver` | `database-sql` | `mcr.microsoft.com/mssql/server:2019-GA-ubuntu-16.04` | `localhost,1434` | `database-sql,1433` |
| `service-postgres` | `database-postgres` | `postgres:alpine3.14` | `localhost:5434` | `database-postgres:5432` |
| `service-mongo` | `database-mongo` | `mongo:5.0.2` | `localhost:27018` | `database-mongo:27017` |

SQL Server usa habitualmente `servidor,puerto` en las cadenas de conexión. Si tu herramienta ofrece campos separados, escribe cada valor en su campo. MySQL también publica `33061:33060` para el protocolo X. MicroPedidos utiliza el puerto clásico `3306` dentro de Docker.

## 6. Ubicar y validar el archivo

Abre PowerShell en la carpeta `dockerCompose\DataBase`. Ajusta la ruta a la ubicación de tu repositorio.

```powershell
Set-Location 'D:\codeDev\codeSource\appDistri20262\eCommerce\dockerCompose\DataBase'
Get-ChildItem .\docker-compose-databases.yml
docker compose -f .\docker-compose-databases.yml config --services
```

Debes ver `service-mysql`, `service-sqlserver`, `service-postgres` y `service-mongo`. La opción `-f` indica qué archivo usar porque tiene un nombre personalizado.

## 7. Opción A. Levantar todos los motores

```powershell
docker compose -f .\docker-compose-databases.yml up -d
```

Si tu instalación ofrece el comando con guion, el equivalente es:

```powershell
docker-compose -f .\docker-compose-databases.yml up -d
```

Compose obtiene las imágenes necesarias, crea o reutiliza los contenedores y los inicia. `-d` los deja en segundo plano y devuelve el control a PowerShell.

## 8. Opción B. Levantar solo el motor que necesitas

Para SQL Server, ejecuta una de estas dos variantes según tu instalación.

```powershell
docker compose -f .\docker-compose-databases.yml up -d service-sqlserver
```

```powershell
docker-compose -f .\docker-compose-databases.yml up -d service-sqlserver
```

**El nombre comprobado en el YAML es `service-sqlserver`**. Usa `database-sql` al consultar el contenedor con comandos como `docker logs`. El alias `service-sql` no figura en el archivo.

Para otro motor, elige el comando correspondiente.

```powershell
docker compose -f .\docker-compose-databases.yml up -d service-mysql
docker compose -f .\docker-compose-databases.yml up -d service-postgres
docker compose -f .\docker-compose-databases.yml up -d service-mongo
```

Los motores no tienen dependencias entre ellos. Si eliges uno, los demás conservan su estado. Para iniciar ambos motores de eCommerce juntos:

```powershell
docker compose -f .\docker-compose-databases.yml up -d service-sqlserver service-mysql
```

## 9. Opción C. Descargar e iniciar en dos pasos

```powershell
docker compose -f .\docker-compose-databases.yml pull service-sqlserver
docker compose -f .\docker-compose-databases.yml up -d service-sqlserver
```

1. **`pull` descarga la imagen**. Puedes verla en `docker image ls`. La descarga por sí sola no crea ni inicia un contenedor.
2. **`up -d` crea o reutiliza el contenedor y lo inicia**. En esta etapa se aplican los puertos, las variables y la red del YAML.

Las dos líneas permiten preparar las imágenes antes de clase o diagnosticar por separado la descarga y el arranque. Si falla `pull`, revisa el acceso al registro. Si la descarga funciona y el proceso termina tras `up`, revisa el estado y los logs. En un arranque habitual basta con `up -d`.

Para otro motor, sustituye `service-sqlserver` en ambas líneas por `service-mysql`, `service-postgres` o `service-mongo`.

## 10. Verificar la conexión

```powershell
docker compose -f .\docker-compose-databases.yml ps -a
docker compose -f .\docker-compose-databases.yml logs --tail 50 service-sqlserver
docker logs --tail 50 database-sql
```

`docker compose logs` recibe el nombre del servicio y `docker logs` recibe el nombre del contenedor. El estado `Up` indica que el proceso está ejecutándose. El motor aún puede estar inicializándose. Confirma que acepta conexiones desde un cliente de bases de datos con los puertos de la tabla y las credenciales del laboratorio.

El YAML inicia los motores. En un equipo nuevo, prepara las bases y tablas de eCommerce mediante el procedimiento de la materia antes de probar los microservicios.

## 11. Detener y reanudar

```powershell
docker compose -f .\docker-compose-databases.yml stop service-sqlserver
docker compose -f .\docker-compose-databases.yml start service-sqlserver
```

`stop` conserva el contenedor y `start` vuelve a iniciarlo. Si omites el nombre en `stop`, se detienen los contenedores del proyecto. El YAML actual no declara volúmenes nombrados para los motores. Respalda los datos que debas conservar antes de eliminar o recrear contenedores. `down` elimina los contenedores del proyecto y `down -v` puede eliminar los volúmenes asociados.

## 12. Ejercicio de comprobación

1. Ejecuta `docker version` y comprueba las secciones `Client` y `Server`.
2. Desde la carpeta del YAML, ejecuta `docker compose -f .\docker-compose-databases.yml pull service-mysql` y localiza la imagen con `docker image ls`.
3. Ejecuta `docker compose -f .\docker-compose-databases.yml up -d service-mysql`. Identifica `database-mysql` y su puerto publicado con `docker ps`.
4. Conéctate desde Windows al puerto `3307`. Explica qué dirección usaría MicroPedidos dentro de `netappdistri`.
5. Detén MySQL con `docker compose -f .\docker-compose-databases.yml stop service-mysql`. Compara `docker ps` con `docker ps -a` y vuelve a iniciarlo con `docker compose -f .\docker-compose-databases.yml start service-mysql`.
