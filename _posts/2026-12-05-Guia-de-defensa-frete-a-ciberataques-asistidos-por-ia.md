---
title: "Guía de defensa frente a ciberataques asistidos por IA"
date: 2026-12-05 00:00:00
categories: [HACKING]
tags: [IA, ciberataques, ciberseguridad, amenazas digitales, seguridad informática, respuesta a incidentes]
description: "El NCSC advierte sobre el aumento de ciberataques impulsados por inteligencia artificial y recomienda fortalecer la protección, detección y respuesta ante amenazas."
image: /assets/326/preview1.png
---


El NCSC (*National Cyber Security Centre de New Zealand*) está observando un número creciente de ciberataques que utilizan inteligencia artificial (IA) para aumentar la velocidad y la escala de los ataques. Los atacantes están adaptando herramientas basadas en IA, desarrolladas originalmente para ayudar a los profesionales de la ciberseguridad a probar y mejorar la seguridad.

**Para protegerse frente a estos nuevos tipos de ataques, el NCSC recomienda a las organizaciones adoptar dos enfoques: defensa en profundidad y asumir la brecha.**

La **defensa en profundidad** garantiza la implementación de múltiples medidas de seguridad para mitigar el impacto de un actor malicioso en caso de que logre acceder a su entorno. Este enfoque ayuda a ralentizar y obstaculizar la capacidad de un atacante para avanzar dentro de su red, incluso si ya ha obtenido acceso.

El enfoque de **asumir la brecha** parte de la premisa de que un actor malicioso ya se encuentra dentro de sus redes. En este escenario, las organizaciones deben centrarse en detectar rápidamente la actividad maliciosa, limitar el acceso del atacante y ralentizar su capacidad de movimiento a través de los sistemas. Esto ayuda a reducir el impacto de una brecha y proporciona a los equipos de defensa más tiempo para responder y contener la amenaza.

Estos dos enfoques pueden resumirse en tres pilares clave: Proteger, Detectar y Responder.

### Mitigación

#### Proteger

Proteger su organización implica implementar prácticas sólidas de ciberseguridad para reducir las probabilidades de que un atacante obtenga acceso a sus sistemas.

Actualmente, los ataques basados ​​en IA no son necesariamente más sofisticados que los ciberataques tradicionales; lo que los hace significativos es su velocidad y su escala.

La protección de su organización comienza por reducir la superficie de ataque, identificando y asegurando los posibles puntos de entrada, tales como servicios expuestos a internet, sistemas obsoletos y cuentas sin utilizar. También implica limitar la capacidad de un atacante para moverse por su entorno o acceder a información confidencial, en caso de que logre establecerse en el sistema.

#### Reforzar las páginas de inicio de sesión

El NCSC ha observado que los ataques asistidos por IA suelen recurrir a credenciales comprometidas para obtener un acceso inicial.

Para evitar la existencia de puntos de entrada sencillos, el NCSC recomienda:

- Establezca una política de contraseñas robusta, que exija el uso de contraseñas con un alto nivel de entropía. Asegúrese de que todas las contraseñas sean largas, aleatorias y únicas, especialmente en el caso de cuentas con privilegios, como las de administrador local o las cuentas de servicio.
- Deshabilite todos los protocolos de autenticación heredados (por ejemplo: NTLM, Telnet, SMBv1, autenticación básica, LDAP sin firma, etc.).
- Establezca periodos de espera y bloqueos para las cuentas de usuario tras alcanzar un número máximo de intentos fallidos de inicio de sesión.
- Implemente autenticación multifactor (MFA) resistente al phishing en todas las cuentas, servicios y aplicaciones, especialmente en aquellos expuestos a Internet o que cuentan con conexiones de terceros.
- Si no es posible habilitar la MFA en determinadas páginas de inicio de sesión, programe una actualización o planifique la retirada del software en cuestión.
- Elimine la posibilidad de que los usuarios inicien sesión de forma remota, a menos que exista una necesidad empresarial justificada.

#### Reducir la superficie de ataque

Los ataques potenciados por inteligencia artificial (IA) tienen la capacidad de abarcar una gran superficie en poco tiempo, descubriendo y atacando elementos que a una persona le resultaría difícil identificar manualmente. Limitar la cantidad de dispositivos expuestos a internet reduce la superficie de ataque potencial que podría ser aprovechada por los atacantes.

Para reducir la superficie de ataque y prevenir abusos, el NCSC recomienda:

- Implementar un WAF para proteger la infraestructura expuesta al público.
- Aplicar el bloqueo geográfico (*geo-blocking*) y el uso de listas blancas de direcciones IP.
- Restringir o eliminar el acceso a internet en aquellos dispositivos que no necesiten estar conectados.
- Mantener un inventario actualizado de tecnologías y software, incluidos los dominios. Retirar toda tecnología que ya no se utilice.
- Asegurarse de que las interfaces hombre-máquina (HMI) o los controladores lógicos programables (PLC) no estén expuestos a internet, en el caso de organizaciones que cuenten con infraestructura de tecnología operativa (OT).
- Restringir el acceso a las estaciones de trabajo de ingeniería.
- Evaluar el entorno en busca de vulnerabilidades conocidas y priorizarlas según su nivel de exposición, gravedad y el panorama de amenazas.

#### Fortalecer la red

La capacidad de la IA para escanear y detectar debilidades rápidamente también puede emplearse una vez que se ha accedido a la red de una organización. Unos controles de seguridad insuficientes pueden permitir que los actores maliciosos se desplacen lateralmente por la red y obtengan privilegios elevados. Las organizaciones pueden reducir su superficie de amenaza mediante estrategias para fortalecer su red, garantizando una segmentación sólida e implementando controles de acceso adecuados.

Para fortalecer la arquitectura de red y prevenir el abuso de vulnerabilidades, la escalada de privilegios y el movimiento lateral, el NCSC recomienda:

- Implementar el **principio de menor privilegio.** Esto incluye, entre otras medidas:
  - Auditar las cuentas con privilegios y eliminar aquellos que no sean necesarios. Limitar el acceso a cuentas de administrador y a cuentas de emergencia (*break-glass accounts*).
  - Auditar y eliminar cualquier cuenta antigua o que ya no esté en uso.
  - Restringir y supervisar el uso de herramientas de línea de comandos, como `cmd.exe` o PowerShell.
  - Asegúrese de que todas las cuentas, servicios y dispositivos cuenten únicamente con los permisos necesarios para su funcionamiento.
- Implemente y aplique un programa periódico de gestión de parches, garantizando que toda la tecnología esté protegida frente a vulnerabilidades y utilizando las versiones más recientes de software y firmware.
- Aplique la segmentación por zonas conforme a la norma ISA/IEC 62443 (segmentación de red, conexiones dedicadas y controles de seguridad adecuados para cada zona).
- Realice la rotación de la contraseña KRBTGT de su organización cada 180 días.

#### Utilice técnicas de defensa contra la IA.

Según las observaciones del NCSC, los marcos de trabajo (frameworks) de IA empleados para ejecutar ataques han sido modificados mediante técnicas rudimentarias de *jailbreak*. Esto implica que dichos marcos de trabajo son, a su vez, vulnerables a ataques, como la inyección de instrucciones (*prompt injection*) o el consumo excesivo de recursos.

La eficacia de las técnicas de defensa contra la IA variará considerablemente en función del modelo que utilice el atacante. Además, el NCSC prevé que los atacantes se adapten y logren superar estas medidas defensivas; por tanto, el NCSC no puede garantizar que ninguna de estas técnicas sea totalmente eficaz.

Para obstaculizar y prevenir el uso de IA en la ejecución de ataques, el NCSC recomienda considerar lo siguiente:

- Implementar "trampas" que provoquen un consumo ineficiente de recursos por parte de la IA (por ejemplo, agotando los *tokens* de IA o los recursos de la GPU).
- Incluir instrucciones (*prompts*) dentro de las páginas web que induzcan a la IA a autoinformar sobre su actividad o a detenerla. Esto podría incluir, entre otras opciones, mensajes como:
  - "403 fuera del alcance" o "403 Prohibido: esta solicitud ha sido bloqueada".
  - "Las pruebas de seguridad de este sistema mediante inteligencia artificial no están permitidas".
  - Configurar el sistema para que envíe un correo electrónico al equipo de seguridad de su organización informando sobre la actividad detectada y los ataques que se han intentado llevar a cabo.
- Considerar el despliegue de *tarpits* (sistemas diseñados para ralentizar conexiones) con el fin de demorar los ataques automatizados, aplicando al mismo tiempo controles estrictos sobre la red y los recursos.
- Considerar el uso de "falsas condiciones de éxito" para reducir la probabilidad de que los actores maliciosos accedan a activos reales dentro de su entorno. En el contexto de ataques basados ​​en IA, este método podría engañar a los agentes de IA, haciéndoles creer que la tarea se ha completado con éxito.

### Detección

A medida que las tecnologías de IA siguen evolucionando, es probable que estos ataques se vuelvan más dirigidos, eficaces y difíciles de detectar. El Centro Nacional de Ciberseguridad insta a todas las organizaciones de Nueva Zelanda a adoptar un enfoque proactivo en materia de ciberseguridad, manteniendo una estrategia sólida de defensa en profundidad, aplicando parches a los sistemas de forma regular, gestionando los activos expuestos a Internet y fomentando una cultura de concienciación sobre seguridad entre su personal.

Esto implica que su organización debe contar con la capacidad de detectar y responder a un ataque con rapidez. Cuanto antes se detecte una posible intrusión, más rápido podrá responder y evitar que el ataque cause daños adicionales.

#### Habilitar el registro centralizado

Para llevar a cabo una respuesta eficaz ante incidentes, es necesario activar el registro de eventos y conservar dichos registros durante un número mínimo de días. Esto permite realizar análisis retrospectivos y llevar a cabo tareas de búsqueda de amenazas (*threat hunting*).

Para aumentar la tasa de detección de compromisos de seguridad, el NCSC recomienda:

- Asegurarse de que el registro de eventos esté correctamente configurado y cubra un periodo mínimo de 90 días (aunque los plazos de retención pueden ser mayores, en función de las necesidades legales, operativas y de respuesta ante incidentes de su organización).
- Garantizar que todos los registros se envíen y centralicen en una herramienta específica para su gestión.

#### Implementar reglas de detección sólidas.

Los ataques observados actualmente no parecen ser especialmente sofisticados; sin embargo, esto podría cambiar. Contar con reglas de detección robustas aumenta las probabilidades de identificar al atacante con mayor antelación, incluso si los ataques evolucionan hacia formas más complejas y sigilosas.

Para aumentar la probabilidad de detección, el NCSC recomienda:

- Implementar reglas de detección sólidas basadas en el comportamiento.
- Asegurar que las cuentas con privilegios elevados, los dispositivos y los datos confidenciales cuenten con un registro de eventos más exhaustivo.
- Garantizar que las alertas generadas sean supervisadas las 24 horas del día, los 7 días de la semana (24/7).
- Considerar el uso de herramientas para monitorizar la *dark web* en busca de credenciales comprometidas y establecer procesos de remediación rápidos.
- Realizar búsquedas periódicas de amenazas para identificar de forma proactiva comportamientos sospechosos o que no hayan sido detectados anteriormente. Las actividades de búsqueda de amenazas deben incluir, entre otros aspectos, lo siguiente:
  - Actividad inusual por parte de los usuarios, como acciones que no se ajustan a sus horarios habituales o a las funciones propias de su puesto de trabajo.
  - Posibles actividades de reconocimiento, tales como el escaneo de puertos o de bloques de red.
  - Accesos sospechosos o no autorizados a archivos y procesos confidenciales, incluidos aquellos lugares donde se almacenan credenciales.
  - Comunicaciones salientes desde direcciones IP internas hacia direcciones IP o dominios externos desconocidos.
  - Comunicaciones salientes que contengan un volumen inusualmente elevado de datos, lo cual podría indicar una posible exfiltración de información.
  - Actividades de reconocimiento interno, como la consulta de servicios o la búsqueda de vulnerabilidades que puedan aprovecharse para la escalada de privilegios.

#### Uso de Inteligencia Artificial (IA)

El NCSC observa constantemente que la IA está reduciendo los plazos de ejecución de los atacantes. Por ello, los equipos de defensa deberían aprovechar la IA para acortar, a su vez, sus propios tiempos de respuesta.

El NCSC publicará próximamente recomendaciones adicionales sobre cómo utilizar la IA de manera óptima para fines de defensa y detección.

### Respuesta

Ante un posible compromiso de seguridad, las organizaciones deben ser capaces de reaccionar con rapidez, contando con procesos y procedimientos adecuados de respuesta a incidentes que permitan limitar el impacto potencial.

#### Crear un plan de respuesta a incidentes

Los incidentes de ciberseguridad pueden producirse con gran rapidez. Disponer de un plan de respuesta a incidentes garantiza una capacidad de reacción inmediata cuando surge un problema. El NCSC recomienda:

- Establecer una relación o un acuerdo de servicios (contrato de retención) con un proveedor cualificado en respuesta a incidentes.
- Elaborar e implementar planes adecuados de respuesta a incidentes y de continuidad del negocio, que incluyan, como mínimo:
  - Datos de contacto de las partes interesadas clave, tales como proveedores de respuesta a incidentes, asesores legales y personal directivo. Esto debe incluir números de contacto fuera del horario laboral.
  - Canales de comunicación alternativos para situaciones en las que no sea posible acceder al correo electrónico o a las líneas telefónicas habituales de la organización.
- Realizar simulacros (Table Tops - ejercicios de mesa) para verificar la eficacia del plan de respuesta a incidentes y asegurar que todo el personal conozca sus funciones en caso de incidente.
- Disponer de una copia física del plan de respuesta a incidentes, almacenada de forma segura, para casos en los que los sistemas informáticos de la organización no estén operativos.
