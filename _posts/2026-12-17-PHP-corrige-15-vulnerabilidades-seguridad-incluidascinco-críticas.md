---
title: "PHP corrige 15 vulnerabilidades de seguridad, cinco de ellas críticas"
date: 2026-12-17 00:00:00
categories: [CIBERSEGURIDAD]
tags: [php, vulnerabilidades, seguridad, servidores12]
description: "PHP publica actualizaciones de seguridad para corregir 15 vulnerabilidades, cinco de ellas críticas, que podrían permitir ejecución de código, inyección SQL y comprometer servidores web."
image: /assets/329/preview1.png
---

**El equipo de desarrollo de PHP publicó una actualización de seguridad para corregir 15 vulnerabilidades en todas las versiones actualmente compatibles del lenguaje, cinco de ellas clasificadas como críticas.** Algunas de estas fallas podrían permitir la ejecución remota de código, la manipulación de bases de datos y el compromiso de servidores web.

Uno de los aspectos más preocupantes del anuncio es que dos de las vulnerabilidades afectan al módulo de integración de PHP con Apache y tienen su origen en problemas presentes desde 2003 y 2005. Bajo determinadas configuraciones, estas fallas podrían permitir que un atacante sin autenticación provoque interrupciones en los procesos del servidor e incluso ejecute comandos.

### Cinco vulnerabilidades críticas

Entre los problemas corregidos destacan vulnerabilidades relacionadas con la administración de memoria, el procesamiento de solicitudes y la interacción con bases de datos.

Las cinco fallas críticas identificadas incluyen:

- **CVE-2026-151070 (CVSS 9.3):** vulnerabilidad de inyección SQL que podría permitir modificar consultas y acceder o alterar información almacenada en bases de datos.
- **CVE-2026-150630 (CVSS 9.2):** error de administración de memoria que podría provocar la divulgación de información o la ejecución de código en servidores Apache.
- **CVE-2026-151113 (CVSS 9.2):** falla de tipo *use-after-free* que podría provocar una denegación de servicio y permitir la ejecución de código.
- **CVE-2026-150691 (CVSS 9.2):** problema de limpieza de memoria en OPcache que puede generar corrupción de memoria cuando un proceso se interrumpe durante la compilación.
- **CVE-2026-128988 (CVSS 9.2):** vulnerabilidad de inyección de comandos del sistema operativo que podría permitir ejecutar instrucciones con los privilegios del proceso PHP.

Las otras diez vulnerabilidades incluyen problemas de alta y media gravedad, relacionados con el consumo de recursos, la disponibilidad de los servicios y la seguridad de las aplicaciones web.

### Versiones afectadas y actualizaciones disponibles

Las correcciones están disponibles para todas las ramas de PHP que reciben soporte. Las versiones actualizadas son:

- PHP 8.2.37
- PHP 8.3.38
- PHP 8.4.29
- PHP 8.5.14
- PHP 8.6.1

El equipo de PHP recomienda actualizar a la versión más reciente correspondiente a cada rama para reducir los riesgos de explotación.

Aunque las vulnerabilidades críticas requieren configuraciones no predeterminadas o escenarios específicos, esto no significa que deban ignorarse las actualizaciones.

### Recomendaciones para administradores

Las organizaciones que utilizan PHP en sus sitios web, aplicaciones empresariales o servicios alojados deben revisar sus entornos y tomar medidas preventivas:

- Identificar las versiones de PHP instaladas en sus servidores.
- Aplicar las actualizaciones de seguridad correspondientes.
- Revisar las configuraciones de Apache, OPcache y las conexiones a bases de datos.
- Verificar que las aplicaciones y sus dependencias continúen funcionando correctamente después de actualizar.
- Mantener un monitoreo constante de los servidores y sus registros de actividad.

**La actualización oportuna de los componentes que forman parte de la infraestructura tecnológica es fundamental para reducir la exposición a vulnerabilidades.** Incluso los sistemas que llevan años funcionando pueden contener fallas que pasan desapercibidas hasta que son identificadas y corregidas.

Fuente: [The Hacker News](https://thehackernews.com/2026/12/to-me-my-php-admins-get-ready-for.html).
