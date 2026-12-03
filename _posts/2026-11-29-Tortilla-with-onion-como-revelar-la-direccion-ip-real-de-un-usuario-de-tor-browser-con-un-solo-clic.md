---
title: "TORtilla with Onion: cómo revelar la dirección IP real de un usuario de Tor Browser con un solo clic"
date: 2026-11-29 12:00:00
categories: [VULNERABILIDADES]
tags: [hacking, privacidad,  navegador, vulnerabilidad, seguridad informática, ciberataques, web, ciberseguridad]
description: "Una vulnerabilidad en Tor Browser podría permitir que un sitio web malicioso revele la dirección IP real de sus usuarios. Conoce cómo funciona el ataque y las medidas para protegerte."
image: /assets/324/preview1.png
---

El 26 de noviembre de 2026, Carlos Roque, investigador de seguridad de la empresa Calif, publicó una investigación denominada TORtilla with Onion, en la que demuestra cómo un sitio web malicioso puede romper el anonimato de un usuario de Tor Browser y obtener su dirección IP pública.

El ataque encadena una vulnerabilidad de corrupción de memoria en Gecko, el motor de Firefox, con debilidades en los mecanismos internos de seguridad del navegador. La explotación fue demostrada sobre Tor Browser 15.0.22, utilizando su configuración predeterminada y requiriendo un único clic por parte de la víctima.

La investigación forma parte del programa Patch the Planet de OpenAI, orientado a identificar y corregir vulnerabilidades en proyectos de código abierto.

### ¿Cómo funciona Tor Browser y dónde está el problema?

Tor Browser está basado en una versión modificada y endurecida de Firefox ESR (Extended Support Release), que trabaja junto al servicio Tor, ejecutado como un proceso independiente.

Cuando un usuario accede a un sitio web convencional, su tráfico atraviesa diferentes nodos de la red Tor. El servidor de destino recibe la dirección IP del nodo de salida, mientras que la dirección IP pública del usuario permanece oculta.

En el caso de los servicios .onion, la comunicación se realiza mediante un punto de encuentro (rendezvous point) dentro de la propia red Tor, sin revelar las direcciones IP de los extremos.

Esta arquitectura depende de que el navegador respete las restricciones impuestas a sus comunicaciones de red. Si un atacante consigue que el navegador establezca una conexión directa a Internet, puede romper esa propiedad de anonimato sin comprometer ninguno de los nodos de Tor.

### La vulnerabilidad CVE-2026-92027

El punto de partida del ataque es una vulnerabilidad de tipo Use-After-Free (UAF) en el componente DOM: Streams del motor Gecko.

Este tipo de vulnerabilidad ocurre cuando una aplicación continúa utilizando una referencia a una región de memoria que ya fue liberada y que puede haber sido reasignada a otros objetos.

<img src="/assets/324/324-01.png"  alt="Imagen01" width="500" height="500">

El error se encuentra en el tratamiento de los buffers de memoria utilizados por la API ReadableStream de JavaScript, particularmente en el mecanismo BYOB (Bring Your Own Buffer).

Una gestión incorrecta del ciclo de vida de estos objetos permite conservar referencias a memoria liberada, lo que facilita su lectura y modificación indebida.

### La cadena de explotación

La investigación describe cuatro etapas que permiten transformar un error de gestión de memoria en una pérdida efectiva del anonimato.

1. **Corrupción de memoria.** Mediante contenido JavaScript, el investigador consigue acceder a regiones de memoria liberadas y obtener información sobre la distribución de los componentes del navegador, debilitando las protecciones proporcionadas por ASLR (Address Space Layout Randomization).

2. **Control del proceso de renderizado.** La vulnerabilidad permite alterar el flujo de ejecución mediante una técnica conocida como ROP (Return-Oriented Programming), que reutiliza instrucciones existentes en la aplicación.

3. **Ruptura del aislamiento de seguridad.** El proceso comprometido logra inducir al proceso principal del navegador a realizar operaciones con una autoridad que una página web convencional no debería poseer.

4. **Exposición de la dirección IP.** Una funcionalidad interna del navegador termina estableciendo una comunicación fuera del circuito Tor. El servidor remoto recibe la dirección IP pública de origen de esa conexión.

La navegación original puede continuar utilizando Tor, por lo que el usuario podría desconocer que se produjo una comunicación fuera de la red de anonimización.

### ¿Qué alcance tiene el ataque?

El resultado de la explotación es especialmente relevante para periodistas, activistas, denunciantes, investigadores y personas que utilizan Tor para proteger su identidad frente a terceros.

La dirección IP obtenida podría permitir identificar al proveedor de conectividad, estimar la ubicación geográfica del usuario y correlacionar su actividad con otros registros de red.

Sin embargo, existen algunas precisiones que deben tenerse en cuenta:

- La dirección IP pública no identifica necesariamente a una persona.
- Si el usuario se encuentra detrás de una VPN o de un dispositivo NAT, la dirección obtenida puede corresponder a dicha infraestructura.
- La investigación no demuestra un compromiso del protocolo criptográfico de Tor ni de sus nodos.
- Tampoco demuestra la obtención automática de archivos, contraseñas o privilegios de administrador del sistema operativo.

El problema reside en la seguridad del software utilizado para acceder a la red Tor y en su capacidad para garantizar que todas las comunicaciones respeten las restricciones de anonimización.

### Versiones afectadas y correcciones

Mozilla publicó el boletín de seguridad MFSA 2026-92 el 15 de septiembre de 2026, incluyendo la corrección de CVE-2026-92027.

La vulnerabilidad también afecta a otros productos basados en Gecko. Entre las versiones que incorporaron la corrección se encuentran:

<img src="/assets/324/324-02.png"  alt="Imagen02" width="500" height="500">

Esto no significa que la cadena completa de desanonimización pueda reproducirse en todos esos productos. Comparten la vulnerabilidad inicial, pero el impacto final depende de las características y los mecanismos de seguridad de cada aplicación.

Al 28 de noviembre de 2026, la última versión estable publicada por The Tor Project es Tor Browser 16.0.3, disponible desde el 24 de noviembre.

### Recomendaciones de seguridad
Además de mantener Tor Browser actualizado, quienes necesiten un nivel elevado de anonimato deberían considerar medidas adicionales:

- Utilizar el nivel de seguridad Safest de Tor Browser, que restringe la ejecución de JavaScript.
- Emplear sistemas operativos como Tails o arquitecturas de aislamiento de red como Whonix.
- Impedir mediante controles externos al navegador las conexiones directas a Internet que no atraviesen Tor.
- Utilizar máquinas virtuales o dispositivos dedicados para actividades sensibles.
- Evitar mezclar sesiones de navegación anónima con cuentas vinculadas a la identidad real del usuario.

El uso de una VPN puede modificar la dirección IP expuesta ante una conexión directa, aunque no corrige la vulnerabilidad del navegador ni garantiza por sí mismo el anonimato.

### El problema de confiar el anonimato a una aplicación

Desde el punto de vista de la arquitectura de seguridad, esta investigación plantea una cuestión interesante: ¿debería ser responsabilidad del propio navegador garantizar que ninguna de sus funcionalidades pueda establecer conexiones directas a Internet?

Si el aislamiento depende exclusivamente de las decisiones internas de una aplicación, una vulnerabilidad en cualquiera de sus componentes podría invalidar esa protección.

Una arquitectura más segura consiste en imponer las restricciones de conectividad fuera del navegador, mediante segmentación, aislamiento de procesos y políticas de red que obliguen al tráfico a atravesar Tor.

De esta manera, incluso si un atacante consigue comprometer el navegador, las posibilidades de establecer comunicaciones directas quedan limitadas por controles independientes de la aplicación comprometida.

La seguridad de la red Tor puede mantenerse intacta mientras el anonimato de uno de sus usuarios queda comprometido por un error de memoria en Firefox. Es una demostración práctica de la importancia de la seguridad del endpoint en los sistemas de anonimización.

**Importante:** La vulnerabilidad mencionada estaba corregida más de dos meses antes de la publicación de Calif, por lo que no corresponde presentarla actualmente como un Zero-Day. Tampoco hay evidencia de explotación activa en ataques reales.
