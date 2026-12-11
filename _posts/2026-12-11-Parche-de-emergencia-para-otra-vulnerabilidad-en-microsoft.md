---
title: "Parche de emergencia para otra vulnerabilidad en Microsoft"
date: 2026-12-11 00:00:00
categories: [VULNERABILIDADES]
tags: [microsoft, vulnerabilidades, parches de seguridad, ciberataques, seguridad informática, windows]
description: "Microsoft lanza un parche de emergencia para corregir una nueva vulnerabilidad de seguridad. La actualización busca proteger los sistemas afectados frente a posibles ataques."
image: /assets/328/preview1.png
---

**Microsoft ha publicado una actualización de seguridad fuera del ciclo habitual para una vulnerabilidad crítica que afecta a Internet Information Services (IIS) y que ya está siendo explotada en entornos reales.**

La vulnerabilidad, identificada como CVE-2026-105519 (CVSS de 8.1), consiste en la ejecución remota de código derivada de una resolución incorrecta de la equivalencia de rutas (*path equivalence*).

*"Para que la explotación sea exitosa, es necesario que la aplicación afectada utilice la autenticación mediante formularios de ASP.NET (ASP.NET Forms authentication) y restricciones de acceso basadas en la configuración en un punto final protegido"*, [señaló Microsoft en un boletín de seguridad](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519). *"Estos ajustes, controlados por el administrador, no están presentes en todas las implementaciones"*.

- **Un atacante no autenticado podría explotar esta vulnerabilidad sin necesidad de interacción por parte del usuario,** enviando una solicitud de red especialmente diseñada a una aplicación IIS afectada. Esto, a su vez, podría derivar en las siguientes consecuencias, dependiendo de la configuración de la aplicación:
  - Eludir las restricciones de acceso a la aplicación.
  - Exponer información confidencial.
  - Proporcionar acceso a funcionalidades protegidas.
  - Provocar una denegación de servicio (DoS).
  - Permitir la ejecución remota de código.

Microsoft ha reconocido a dos de sus empleados, Kyle Huang y Yizhou Feng, junto con Yangzheng Li, por el descubrimiento y la notificación de esta vulnerabilidad. La actualización está disponible para las versiones compatibles de Windows y Windows Server.

*"Somos conscientes de que se están produciendo ataques activos; por ello, recomendamos encarecidamente a los clientes que instalen la actualización lo antes posible y completen los reinicios necesarios"*, afirmó Microsoft.

Asimismo, insta a los clientes a priorizar los sistemas IIS expuestos a redes externas y los servidores que alojan aplicaciones críticas para el negocio; deben instalar las actualizaciones más recientes, realizar los reinicios necesarios para que los parches surtan efecto y verificar que las actualizaciones de seguridad se hayan instalado correctamente.

*"Si sospecha o detecta actividad de actores maliciosos en un servidor que ejecuta ASP.NET clásico sobre .NET Framework, investigue si las claves de máquina (machine keys) de ASP.NET u otra información confidencial han podido quedar expuestas"*, [añadió Microsoft](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519). *"Proceda a rotar cualquier clave de máquina que se haya visto comprometida, siguiendo las directrices proporcionadas por Microsoft"*.

Según datos de Censys, existen aproximadamente 2 millones de hosts que ejecutan IIS y cerca de 17,8 millones de sitios web basados ​​en IIS. De estos, se estima que aproximadamente 72.000 hosts IIS —poco menos del 4%— y cerca de 520.000 propiedades web IIS presentan un inicio de sesión coherente con la autenticación basada en formularios (*Forms authentication*).

*"El indicador es coherente con la autenticación basada en formularios, pero no la confirma; además, no se detectan inicios de sesión que aparezcan en respuestas posteriores a la inicial. Por lo tanto, esta cifra no representa ni el número de aplicaciones que utilizan autenticación basada en formularios ni el número de servidores vulnerables"*, [señaló Censys](https://censys.com/advisory/cve-2026-105519/).

Este hallazgo ha llevado a la Agencia de Ciberseguridad y Seguridad de Infraestructuras (CISA) a incluir la vulnerabilidad en su [catálogo de vulnerabilidades explotadas conocidas](https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog), exigiendo a las agencias de la rama ejecutiva civil federal (FCEB) que apliquen las correcciones antes del 13 de diciembre de 2026.

Esta revelación coincide con la explotación generalizada de otra vulnerabilidad crítica en ASP.NET, denominada [NemesIIS (CVE-2026-142748, CVSS: 9,8)](https://blog.segu-info.com.ar/2026/12/nemesiis-vulnerabilidad-critica-en.html). Según datos de Huntress, hasta el 10 de diciembre de 2026 a las 21:16 UTC, se habían visto afectados 3.247 servidores, pertenecientes a unas 2 945 organizaciones gestionadas por 1.656 socios.

Los datos de telemetría de Previdian han registrado 20.193 intentos de explotación de esta vulnerabilidad, provenientes de 1.037 direcciones IP únicas de atacantes, ubicadas en 53 países.
