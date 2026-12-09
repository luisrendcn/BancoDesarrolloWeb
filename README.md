# GoldenBank

![GoldenBank](./goldenbank-frontend/public/goldenbank-icon.png)

**Una experiencia bancaria web para consultar cuentas, seguir movimientos y explorar información del mercado desde un mismo lugar.**

GoldenBank nació como proyecto del curso de Desarrollo Web. Lo construí para poner en práctica la integración de un frontend con una API propia, persistencia en MySQL y servicios externos. La aplicación reúne funciones habituales de una banca digital dentro de un panel sencillo y adaptable a distintos tamaños de pantalla.

## [🎥 Video de demostración](https://youtu.be/LQGZXkww7Ic)

[![Ver la demostración de GoldenBank en YouTube](https://img.youtube.com/vi/LQGZXkww7Ic/hqdefault.jpg)](https://youtu.be/LQGZXkww7Ic)

Haz clic en la miniatura para ver el recorrido por la aplicación.

## El proyecto

Cuando la información de cuentas, movimientos y tasas de cambio vive en servicios separados, seguir la actividad financiera requiere cambiar constantemente de herramienta. GoldenBank propone un panel único para consultar saldos y movimientos, realizar transferencias entre cuentas y revisar tasas de cambio. También integra cotizaciones bursátiles como parte de la vista de mercado.

El proyecto sirve para explorar cómo se conectan las piezas de una aplicación web completa: autenticación, interfaz, reglas de negocio, base de datos e integraciones externas.

## Funcionalidades

- Registro e inicio de sesión con autenticación JWT.
- Creación y consulta de cuentas asociadas al usuario.
- Transferencias entre cuentas y registro de movimientos.
- Panel con saldo total, cuentas y actividad reciente.
- Conversión y consulta de tasas de cambio mediante Frankfurter.
- Consulta de cotizaciones y perfiles de empresas mediante Finnhub.
- Diseño adaptable, navegación entre secciones y tema claro/oscuro.

## Tecnologías

| Área | Tecnologías |
| --- | --- |
| Interfaz | React 19, TypeScript, Vite 8, React Router |
| API principal | Java 21, Spring Boot 4, Spring Data JPA, Spring Security |
| Autenticación | JWT |
| Persistencia | MySQL 8.4 |
| Microservicio de divisas | NestJS 11, TypeScript |
| Datos externos | Frankfurter y Finnhub |
| Contenedores | Docker y Docker Compose |

## Cómo se conectan los servicios

```mermaid
flowchart LR
    U[Usuario] --> F[Frontend React]
    F --> B[API Spring Boot]
    B --> DB[(MySQL)]
    B --> N[Microservicio NestJS]
    N --> X[Frankfurter]
    B --> FH[Finnhub]
```

El navegador se comunica con Spring Boot para las operaciones de la aplicación. El backend gestiona usuarios, cuentas y transferencias; NestJS adapta las consultas de divisas de Frankfurter. Las consultas de mercado pasan por Spring Boot hacia Finnhub.

## Integración de divisas

![Integración del servicio de divisas](./goldenbank-frontend/public/frankfurter-integration.svg)

## Ejecutar con Docker

### Requisitos

- Docker Desktop con Docker Compose v2.
- Git para clonar el repositorio.

### Iniciar la aplicación

1. Clona el repositorio y entra a la carpeta:

   ```powershell
   git clone https://github.com/luisrendcn/BancoDesarrolloWeb.git
   cd BancoDesarrolloWeb
   ```

2. Crea un archivo `.env` en la raíz con estas variables. Usa valores propios para las contraseñas y el secreto JWT:

   ```env
   MYSQL_DATABASE=db_bank
   MYSQL_ROOT_PASSWORD=define-una-clave-para-mysql
   APP_JWT_SECRET=define-un-secreto-largo-de-al-menos-32-caracteres
   ```

3. Construye e inicia los servicios:

   ```powershell
   docker compose up --build -d
   ```

4. Abre [http://localhost:5173](http://localhost:5173), crea una cuenta y explora el panel.

Para revisar el estado de los servicios y sus registros:

```powershell
docker compose ps
docker compose logs -f
```

La configuración completa de Docker y los comandos para detener los servicios están en [DOCKER.md](./DOCKER.md).

## Estructura del repositorio

- [`goldenbank-frontend/`](./goldenbank-frontend/): interfaz React y TypeScript.
- [`01-backend-springboot/`](./01-backend-springboot/): API, autenticación y lógica de cuentas y transferencias.
- [`04-servicio-propio-nestjs/`](./04-servicio-propio-nestjs/): microservicio para las tasas de cambio.
- [`docker-compose.yml`](./docker-compose.yml): configuración para ejecutar los servicios en conjunto.
- [`DOCKER.md`](./DOCKER.md): guía de Docker y comandos de operación.

## Documentación de las APIs

Al ejecutar el backend localmente, la documentación Swagger está disponible en [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html). La especificación OpenAPI se puede consultar en [http://localhost:8080/v3/api-docs](http://localhost:8080/v3/api-docs).

## Configuración de Finnhub

Para consultar cotizaciones y perfiles del mercado, configura una clave de Finnhub en el entorno del backend mediante `FINNHUB_API_KEY`. Las demás funciones principales, incluidas cuentas, transferencias y tasas de cambio, no dependen de esa clave.
