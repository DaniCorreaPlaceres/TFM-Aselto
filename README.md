# Aselto

**Tus finanzas bajo control.** Aselto es una plataforma web para que personas autónomas, sociedades y asesorías organicen documentos económicos y hagan seguimiento de su actividad. Forma parte del Trabajo de Fin de Máster de Daniel Correa Placeres.

El cliente sube una factura o justificante y revisa los datos extraídos antes de confirmarlos. Si trabaja con una asesoría, su equipo puede revisar y validar el registro. Aselto reúne después los movimientos y muestra el estado del trimestre. **La IA propone datos; una persona los revisa y confirma.** La plataforma no presenta impuestos ni sustituye el criterio profesional.

## 1. Descripción general

La aplicación permite trabajar con varios perfiles y mantener aislada la información de cada asesoría:

- **Superadmin:** administra las altas de asesorías y clientes independientes. No accede a los documentos, cifras ni conversaciones privadas de las asesorías.
- **Admin de asesoría:** administra su equipo y sus clientes, y revisa su actividad.
- **Gestor:** revisa documentos, trimestres y comunicaciones de su asesoría.
- **Cliente:** autónomo o sociedad que añade documentos y consulta su actividad, vinculado a una asesoría o de forma independiente.

El proyecto sigue una arquitectura de monolito modular. La web y la API reutilizan los mismos casos de uso; el dominio no depende de Doctrine, HTTP ni del proveedor de IA. La información de negocio se consulta dentro del ámbito y los permisos de cada usuario.

## 2. Stack tecnológico

| Área | Tecnología |
| --- | --- |
| Lenguaje y backend | PHP 8.4 o superior, Symfony 7.4 |
| Persistencia | MySQL 8.4, Doctrine ORM y Doctrine Migrations |
| Interfaz web | Twig, Stimulus, Turbo, AssetMapper, Bootstrap 5 y Sass/SCSS |
| API | API REST JSON, JWT con claves RSA y contrato OpenAPI 3.0.3 |
| Actualizaciones | Mercure para actualizaciones privadas en tiempo real |
| Procesos | Symfony Messenger con transporte Doctrine |
| Documentos | Almacenamiento privado en `var/storage`, con acceso sujeto a permisos |
| Entorno local | Docker Compose, Nginx y Mailpit |
| Calidad | PHPUnit, PHPStan, PHP-CS-Fixer y pruebas JavaScript con Node.js 22 |

La imagen Docker del proyecto utiliza PHP 8.5; PHP 8.4 es la versión mínima indicada por las dependencias y CI. La [memoria del proyecto](docs/memoria.md) recoge las decisiones de arquitectura y producto.

## 3. Instalación y ejecución

### Requisitos

- Git.
- Docker Desktop con Docker Compose.
- Puertos locales disponibles: 8080, 3306, 8025, 1025 y 9080.

No hace falta instalar PHP, Composer ni MySQL en el equipo anfitrión. La configuración de Compose publica los servicios de desarrollo solo en `127.0.0.1`; no habilita acceso desde otros equipos.

### Preparar una copia nueva

Clonar el repositorio y cambiar a la rama de integración:

```powershell
git clone https://github.com/DaniCorreaPlaceres/TFM-Aselto.git
Set-Location TFM-Aselto
git switch develop
```

Antes de arrancar, crear `.env.local` con valores privados propios y preparar las claves JWT siguiendo la [guía de instalación local](docs/local-installation.md). La guía incluye el procedimiento completo para Windows y Docker, configuración, recursos, migraciones y comprobación del entorno.

Con la configuración privada preparada, ejecutar desde la raíz:

```powershell
docker compose up -d --build app web mercure
docker compose exec -T app php bin/console importmap:install
docker compose exec -T --user www-data app php bin/console lexik:jwt:generate-keypair --skip-if-exists
docker compose exec -T --user www-data app php bin/console doctrine:migrations:migrate --no-interaction
docker compose exec -T --user www-data app php bin/console sass:build
docker compose exec -T --user www-data app php bin/console app:seed-demo
docker compose up -d --build styles quarter_updates
```

La carga de demostración utiliza datos ficticios. El comando conserva los datos y las contraseñas existentes si ya se cargó. Para instrucciones detalladas y solución de problemas, consulta [Instalación local](docs/local-installation.md) y [Demostración del TFM](docs/demo.md).

### Arranque habitual

Una vez configurado el entorno:

```powershell
docker compose up -d
```

| Servicio | Dirección |
| --- | --- |
| Aplicación web | [http://localhost:8080](http://localhost:8080) |
| Comprobación del entorno | [http://localhost:8080/salud](http://localhost:8080/salud) |
| API interactiva (Swagger UI) | [http://localhost:8080/api/docs](http://localhost:8080/api/docs) |
| Buzón de correo de desarrollo (Mailpit) | [http://localhost:8025](http://localhost:8025) |

Para detener los servicios, ejecutar `docker compose down`. Los datos de MySQL se guardan en un volumen de Docker.

## 4. Acceso a producción

La aplicación está publicada en [https://aselto.com/](https://aselto.com/). La documentación interactiva de la API está disponible en [https://aselto.com/api/docs](https://aselto.com/api/docs).

Usa estas cuentas de demostración para acceder a la instancia publicada:

| Perfil | Correo | Contraseña |
| --- | --- | --- |
| Asesoría | `demo-asesoria@aselto.com` | `Asesoria43264326.` |
| Autónomo | `demo-autonomo@aselto.com` | `Autonomo43264326.` |

Son cuentas demo; no introduzcas información personal ni documentos reales.

## 5. Estructura del proyecto

```text
src/
  Asesoria/       Gestión de asesorías, equipos y permisos
  Cliente/        Perfiles de autónomos y sociedades
  Comunicacion/   Conversaciones, solicitudes y adjuntos
  Documento/      Subida, extracción y revisión de documentos
  Finanzas/       Resúmenes, trimestres, cierres e históricos
  Identidad/      Usuarios, acceso y activación
  Shared/         Elementos compartidos entre módulos
  Controller/     Controladores compartidos, como salud
  Entity/         Entidades Doctrine compartidas
  Repository/     Repositorios compartidos
  Documento/
    Domain/
    Application/
    Infrastructure/
    Ui/
templates/        Plantillas Twig
assets/           JavaScript y estilos Sass/SCSS
public/           Punto de entrada y recursos públicos
config/           Configuración de Symfony
migrations/       Migraciones de la base de datos
docker/           Configuración de PHP y Nginx para desarrollo
openapi/          Contrato de la API
tests/            Pruebas unitarias, de integración y de flujos
docs/             Memoria, instalación, demostración y fichas SDD
```

Cada módulo de negocio separa `Domain`, `Application`, `Infrastructure` y `Ui`. La estructura sigue la arquitectura modular definida en la [memoria](docs/memoria.md), y los casos de uso de web y API comparten la lógica de aplicación.

## 6. Funcionalidades principales

- Acceso por roles, activación por correo, invitaciones y recuperación de contraseña.
- Gestión de asesorías, equipos, clientes autónomos y sociedades, con aislamiento entre asesorías.
- Carga de facturas y justificantes en PDF o imagen, con revisión del original y almacenamiento privado.
- Extracción de datos mediante IA configurable; si no está configurada, se muestra una propuesta de ejemplo. La revisión manual está disponible si falla la extracción.
- Revisión humana de los campos, borradores, confirmación por el cliente, validación o rechazo por la asesoría y solicitud de justificantes adicionales.
- Registro de IVA, IGIC o IPSI según el territorio; admite exenciones y campos opcionales de recargo de equivalencia y retención, con revisión por parte de la persona usuaria.
- Resúmenes por trimestre, movimientos pendientes, cierres con instantánea histórica y reaperturas autorizadas.
- Conversaciones entre cliente y asesoría, solicitudes de información y adjuntos privados.
- Interfaz adaptable, listados con búsqueda y filtros, y exportación a Excel o CSV.
- API JSON autenticada con JWT para identidad, documentos, trimestres y comunicación; incluye contrato OpenAPI y Swagger UI.

### Acceso de prueba

Después de cargar los datos de demostración con `app:seed-demo`, puedes entrar en [http://localhost:8080/entrar](http://localhost:8080/entrar) con:

| Campo | Valor |
| --- | --- |
| Correo | `demo-admin-sol@example.test` |
| Contraseña inicial | `aselto-demo` |
| Perfil | Admin de Asesoría Sol |

La contraseña inicial es común a las diez cuentas ficticias de la demostración local. Otros perfiles y recorridos están descritos en [docs/demo.md](docs/demo.md). Si una contraseña local se cambia, volver a cargar la demostración no la restablece.

## 7. Documentación y alcance

- [Índice de documentación](docs/README.md).
- [Memoria de producto y arquitectura](docs/memoria.md).
- [Instalación local paso a paso](docs/local-installation.md).
- [Usuarios y recorridos de demostración](docs/demo.md).
- [Guía de la API](docs/api/README.md) y [contrato OpenAPI](openapi/openapi.yaml).
- [Catálogo de pruebas](docs/testing/unit-tests.md).
- [Ficha de especificaciones por tarea](docs/sdd/README.md).

La versión de producto está en preparación como `1.0.0-dev`; la versión del contrato API es independiente (`0.6.0`). Consulta [versionado](docs/versioning.md) para el estado actualizado.

El alcance de este TFM es la plataforma web y su API. La aplicación móvil, la presentación oficial de impuestos, los bancos, el plan contable y la facturación de la plataforma no están implementados. Los cálculos y campos fiscales sirven para organizar y revisar información, no para determinar por sí solos la validez fiscal de un documento.
