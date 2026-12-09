# GOB-ID

[![Licencia: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

*Read this in English: [README.md](README.md)*

Plataforma de código abierto de identidad digital y control de acceso para las aplicaciones del Estado. Muchas aplicaciones comparten un solo inicio de sesión y una administración común de usuarios, instituciones, roles, permisos y políticas de acceso. GOB-ID es la capa de identidad de [GovOS](https://publicintelligence.ai/es/govos), la infraestructura pública digital de código abierto del Center for Public Intelligence (CPI).

## Descripción y contexto

GOB-ID da a todas las aplicaciones del Estado un inicio de sesión compartido y una forma común de administrar usuarios, instituciones, roles, permisos y políticas de acceso.

**Qué hace.** Las aplicaciones envían a las personas a GOB-ID para iniciar sesión y reciben un token con la organización, la aplicación y los permisos de la persona. El personal administrador registra cada aplicación una sola vez, decide con roles qué puede hacer cada persona en ella, limita el acceso por rango de IP o por horario, y ve y revoca las sesiones activas. Los servicios sin una persona usan credenciales de máquina a máquina. Junto a GOB-ID, IdentityHub ofrece las consultas de personas y entidades jurídicas.

**Contexto.** GOB-ID lo desarrolla y mantiene el Center for Public Intelligence (CPI), un laboratorio sin fines de lucro de investigación e implementación con sede en Santo Domingo, República Dominicana, como la capa de identidad compartida de GovOS, una infraestructura pública digital abierta para los servicios del Estado descrita en el paper *The Operative Republic*. Se creó primero para servicios del gobierno de la República Dominicana y cualquier gobierno puede desplegarlo.

**Desafíos que aborda.**

- **Una contraseña distinta para cada sistema.** Cada sistema nuevo deja de construir su propio inicio de sesión; las personas usan una sola cuenta en todas las aplicaciones.
- **Permisos dispersos.** GOB-ID mantiene separados *quién eres*, *dónde trabajas* y *qué puedes hacer*, para que los permisos sean coherentes en todas las aplicaciones.
- **Control del acceso.** Las políticas, los roles y las sesiones se administran en un solo lugar, y las sesiones se pueden revocar cuando una cuenta queda comprometida.

## Componentes

| Componente | Carpeta | Tecnología |
|---|---|---|
| API de GOB-ID | [`GobID-BackEnd/`](GobID-BackEnd/README.md) | .NET 8 |
| Web de GOB-ID: páginas de inicio de sesión y consola de administración | [`GobID-FrontEnd/`](GobID-FrontEnd/README.md) | Angular 20 |
| Base de datos de GOB-ID | [`GobID-DB/`](GobID-DB/README.md) | Scripts SQL (PostgreSQL y SQL Server) |
| API de IdentityHub: consultas de personas y entidades jurídicas | [`IdentityHub-BackEnd/`](IdentityHub-BackEnd/README.md) | .NET 10 |
| Manual técnico | [`docs/`](docs/README.md) | Markdown |
| Despliegue de referencia | [`deploy/`](deploy) | Docker |

## Documentación

- Manual de usuario: [español](docs/Manual_Usuario_GOB-ID.pdf) · [inglés](docs/User_Manual_GOB-ID.pdf)
- [Casos de uso](docs/USE_CASES.md) (en inglés)
- [Manual técnico](docs/README.md) (en inglés): arquitectura, instalación, configuración, backend, frontend, base de datos, IdentityHub, seguridad, integración y despliegue.

## Instalación

La guía paso a paso está en inglés, en [docs/installation.md](docs/installation.md): requisitos, dependencias con sus versiones, las dos bases de datos con sus datos mínimos, las dos API, la aplicación web y el primer inicio de sesión. Todos los paquetes se instalan desde registros públicos, sin credenciales privadas. Para servidores, el [manual de despliegue](docs/deployment.md) explica la instalación con Docker.

En un servidor, nunca guarde secretos en el repositorio, mantenga IdentityHub en una red interna (no tiene autenticación) y publique solo la ruta `/api/` de la API. La [lista de verificación de seguridad](docs/security.md#hardening-checklist) tiene todos los pasos.

## Cómo conectar una aplicación

Cada aplicación se registra en la consola y envía a las personas a la página de inicio de sesión de GOB-ID. Después cambia el código que recibe por un token de acceso y un token de renovación, y valida los tokens con su propia llave. La [guía de integración](docs/integration.md) (en inglés) tiene los detalles y ejemplos.

## Cómo contribuir

- Las contribuciones se proponen con un pull request en GitHub contra la rama `development`. La guía completa está en [CONTRIBUTING.md](CONTRIBUTING.md) (en inglés).
- Todas las personas que participan siguen el [código de conducta](CODE_OF_CONDUCT.md).
- Las vulnerabilidades de seguridad se reportan según [SECURITY.md](SECURITY.md).
- Quién mantiene el proyecto y cómo se atienden los reportes: [MAINTAINERS.md](MAINTAINERS.md).

## Autores

GOB-ID e IdentityHub los desarrolla y mantiene el **Center for Public Intelligence (CPI)**. Se diseñaron y construyeron con la participación de:

| Nombre | Rol |
|---|---|
| Rainier Mallol | Diseño de la arquitectura de software |
| José Ant. Cid Troncoso | Ingeniero principal |
| Angel Peña | Ingeniero |
| Frailin Ogando | Ingeniero |
| Cristian Jimenez | Ingeniero |

Mantenimiento: Rainier Mallol y José Cid.

Esta lista reconoce la participación en el diseño y desarrollo de GOB-ID e IdentityHub. No otorga derechos de autor, propiedad, licencia ni ningún otro derecho sobre el software o su nombre. Todos los derechos pertenecen a los titulares indicados en la sección Licencia.

## Licencia

Copyright 2026 Rainier Christopher Domingo Mallol Cotes, Jean Antonio Garcia Periche y Melissa Michelle Muñoz Suro, cofundadores del Center for Public Intelligence (CPI).

Publicado bajo la [Licencia Apache, versión 2.0](LICENSE). Ver [`NOTICE`](NOTICE).

## Recursos adicionales

- [Página de GOB-ID](https://publicintelligence.ai/es/gob-id)
- [Evidencias para el Estándar de Bienes Públicos Digitales y el catálogo Código para el Desarrollo del BID](https://publicintelligence.ai/es/gob-id/dpg)
- [GovOS, la infraestructura pública digital de código abierto del CPI](https://publicintelligence.ai/es/govos)
- [Resumen de la solución GovOS](docs/GovOS_Solution_Overview.pdf) (en inglés)
