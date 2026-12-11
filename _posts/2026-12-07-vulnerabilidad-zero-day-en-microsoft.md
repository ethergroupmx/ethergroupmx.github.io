---
title: "Vulnerabilidad Zero-Day en Microsoft"
date: 2026-12-07 00:00:00
categories: [VULNERABILIDADES]
tags: [vulnerabilidades, ciberseguridad, seguridad informática]
description: "Una vulnerabilidad Zero-Day en productos de Microsoft pone de manifiesto la importancia de mantener los sistemas actualizados y reforzar las medidas de seguridad."
image: /assets/327/preview1.png
---


Los atacantes están explotando una vulnerabilidad previamente desconocida en Outlook Web Access, la interfaz de correo web de Microsoft Exchange Server (en instalaciones locales), según informó Microsoft el domingo.

Un correo electrónico especialmente diseñado puede ejecutar código JavaScript malicioso en la sesión de correo web del usuario cuando este abre el mensaje y se cumplen ciertas condiciones de interacción adicionales.

**La vulnerabilidad, identificada como CVE-2026-145693 (CVSS de 9,3), afecta a Exchange Server Subscription Edition en cualquier nivel de actualización.** Exchange Online no se ve afectado. Aún no existe un parche: la empresa ha reactivado una medida de protección temporal que implementó originalmente en mayo y ha indicado que más adelante lanzará una actualización definitiva, aunque sin especificar una fecha.

El atacante no necesita contar con una cuenta propia. El fallo de tipo *cross-site scripting (XSS)* se activa dentro de la sesión de correo web de la víctima —en el navegador, no en el servidor Exchange propiamente dicho—, y el código que se ejecuta allí puede leer o enviar correos en nombre de la víctima. La documentación del proveedor no detalla exactamente qué tipo de interacción adicional es necesaria, más allá de la simple apertura del mensaje.

### Verificación de la medida de mitigación

Esta protección consiste en la misma medida que la empresa utilizó para la vulnerabilidad CVE-2026-42897 —un fallo similar en el correo web detectado en mayo—; por tanto, los servidores que aún la mantienen activa ya están protegidos, según el boletín de seguridad de Microsoft.

En los servidores que cuentan con la actualización de junio de 2026 o una versión posterior, el servicio Exchange Emergency Mitigation (EM) aplica la protección de forma automática. Este servicio viene habilitado por defecto y busca nuevos archivos de mitigación aproximadamente cada hora. Las versiones anteriores no pueden utilizar los archivos de mitigación publicados desde julio, por lo que no recibirán esta protección automáticamente.

El inconveniente es que, tras instalar la [actualización de seguridad de julio](https://techcommunity.microsoft.com/blog/Exchange/released-july-2026-exchange-server-security-updates/4534146), se indicó a los administradores que eliminaran precisamente esta medida de protección. Las instrucciones de dicha actualización también explicaban cómo impedir que la medida de mitigación se volviera a aplicar; una vez bloqueada, la protección no se reactiva por sí sola.

El primer paso consiste en comprobar el estado de cada servidor. El siguiente comando, extraído de la [documentación del servicio EM](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-emergency-mitigation-service), permite listar las medidas de mitigación aplicadas y bloqueadas en todos los servidores:

```powershell
Get-ExchangeServer | Format-List Name,MitigationsApplied,MitigationsBlocked
```

El *script Exchange Health Checker*, disponible en [aka.ms/ExchangeHealthChecker](https://aka.ms/ExchangeHealthChecker), también proporciona información sobre el servicio de mitigación.

Los servidores que no pueden utilizar el servicio automático, como aquellos en entornos desconectados, pueden aplicar la protección manualmente mediante el script EOMT, que puede descargarse desde aka.ms/UnifiedEOMT. El comando utiliza el identificador CVE de mayo, ya que se trata de la misma protección, tal como indican las [instrucciones originales de mitigación](https://techcommunity.microsoft.com/blog/Exchange/addressing-exchange-server-may-2026-vulnerability-cve-2026-42897/4518498):

```powershell
.\EOMT.ps1 -CVE "CVE-2026-42897"
```

Esta mitigación es una medida temporal y no sustituye a la próxima actualización. Además, no ofrece protección en Internet Explorer ni en el modo IE de Edge, ya que estos navegadores carecen de soporte para la Política de Seguridad de Contenido (Content Security Policy).

Su aplicación conlleva efectos secundarios conocidos:

- La impresión de calendarios desde Outlook Web Access deja de funcionar.
- Es posible que las imágenes incrustadas en los mensajes no se muestren.
- Los calendarios publicados pueden generar un error HTTP 500.
- La comprobación de estado OWACalendar.Proxy puede indicar un estado de error (*unhealthy*).

La vulnerabilidad de día cero de mayo, CVE-2026-42897, fue explotada de la misma manera: a través de correos electrónicos manipulados que se abrían en la interfaz de correo web. La actualización de seguridad de junio corrigió este fallo, y en julio se recomendó retirar la mitigación.

La empresa no ha aclarado si ambas vulnerabilidades comparten una causa raíz común.

**Exchange Server 2016 y 2019 no recibirán ninguna corrección.** Ambas versiones han quedado fuera de soporte y ya no se someten a pruebas de vulnerabilidad; además, el programa de pago que extendía sus actualizaciones de seguridad finalizó en octubre, según informó la compañía junto con sus actualizaciones de seguridad de noviembre. La recomendación es considerar estos sistemas como permanentemente vulnerables.
