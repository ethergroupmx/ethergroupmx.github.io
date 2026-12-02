---
title: "Tarpits y Laberintos digitales para atrapar y engañar a los bots de IA"
date: 2026-12-02 12:00:00
categories: [CIBERSEGURIDAD]
tags: [IA, ciberseguridad, seguridad web, amenazas digitales]
description: "Los Tarpits y laberintos digitales utilizan contenido señuelo para ralentizar, confundir y engañar a los bots de inteligencia artificial, limitando la extracción automatizada de información."
image: /assets/323/preview1.png
---

El crecimiento de la inteligencia artificial generativa ha provocado un incremento del tráfico automatizado destinado a recopilar información de sitios web para entrenar modelos de lenguaje (LLM).

Muchos de estos crawlers ignoran las restricciones establecidas en el archivo robots.txt, realizan millones de solicitudes y generan costos de infraestructura para los propietarios de los sitios web, sin que estos reciban necesariamente una contraprestación por sus contenidos.

En marzo de 2025, Cloudflare informó que los crawlers de IA generaban más de 50.000 millones de solicitudes diarias contra su infraestructura, cerca del 1% de todo el tráfico web que procesaba.

Como respuesta, comenzaron a popularizarse nuevas aplicaciones de una técnica de ciberseguridad que existe desde hace décadas: los tarpits, ahora adaptados para atrapar bots mediante laberintos de contenido generado artificialmente.

### ¿Qué es un tarpit?
Un tarpit (literalmente, pozo de alquitrán) es un mecanismo de defensa que busca ralentizar o retener las conexiones de sistemas automatizados, obligándolos a consumir tiempo y recursos computacionales.

A diferencia de un firewall que rechaza inmediatamente una conexión, el tarpit simula aceptar la comunicación, pero dificulta o retrasa su progreso.

Esta técnica se utiliza desde principios de los años 2000 para combatir gusanos informáticos, spam, escaneos de puertos y ataques automatizados de fuerza bruta.

Los tarpits forman parte de las tecnologías de Cyber Deception, aunque tienen objetivos diferentes a los honeypots tradicionales. Por ejemplo, un honeypot busca atraer, identificar y estudiar a un atacante. Un tarpit busca principalmente consumir sus recursos. Ambos mecanismos pueden combinarse dentro de una misma solución.

### Laberintos digitales para crawlers de IA

Los nuevos tarpits aprovechan una característica propia de los crawlers: su tendencia a seguir los enlaces encontrados dentro de cada página para descubrir nuevos contenidos.

Un link maze o laberinto de enlaces consiste en un conjunto de páginas artificiales que contienen referencias hacia otras páginas igualmente artificiales. El crawler puede recorrer miles de URLs sin llegar a encontrar información útil del sitio original.

El propósito es incrementar el costo del scraping y reducir su rentabilidad. En determinadas implementaciones también se intenta contaminar los datos recopilados para el entrenamiento de los modelos.

### Herramientas para atrapar crawlers de IA

#### Nepenthes
Nepenthes es una herramienta cuyo nombre hace referencia a un género de plantas carnívoras. El software genera dinámicamente páginas web con contenido artificial y enlaces hacia nuevas páginas. También puede introducir demoras en las respuestas HTTP, combinando las técnicas tradicionales de tarpitting con laberintos de navegación. Su desarrollador comenzó el proyecto como respuesta al scraping indiscriminado de contenidos por parte de empresas de inteligencia artificial.

#### Iocaine
Inspirado en Nepenthes, Iocaine se integra con servidores web mediante un reverse proxy y entrega contenido artificial a los crawlers identificados como indeseados. Utiliza técnicas de generación de texto de bajo costo computacional, incluyendo cadenas de Markov, para producir grandes cantidades de información aparentemente legítima.

Uno de sus objetivos es el Data Poisoning: introducir contenido de baja calidad en los datos recopilados para el entrenamiento de modelos de IA. Su efectividad depende de que ese contenido consiga superar los filtros de limpieza y validación utilizados por los desarrolladores de LLM.

#### Cloudflare AI Labyrinth
En marzo de 2025, Cloudflare presentó su propia implementación comercial de esta técnica, disponible incluso para los usuarios de su plan gratuito.

AI Labyrinth utiliza inteligencia artificial generativa para crear contenido señuelo. A diferencia de Iocaine, Cloudflare busca generar información sobre hechos científicos reales, evitando contribuir deliberadamente a la desinformación.

El contenido se genera previamente mediante Workers AI y se almacena en Cloudflare R2, reduciendo el costo de procesamiento durante cada solicitud. Además, las interacciones con los señuelos permiten obtener información sobre el comportamiento de los crawlers y mejorar los mecanismos de identificación y fingerprinting de bots.

### Comparación de herramientas

<img src="/assets/323/323-01.png"  alt="Imagen01" width="500" height="500">

Anubis utiliza un enfoque diferente: exige al cliente resolver un desafío computacional (Proof of Work) antes de permitirle acceder al contenido. El costo puede resultar prácticamente imperceptible para un visitante ocasional, pero significativo para un crawler que realiza millones de solicitudes.

### ¿Por qué robots.txt ya no es suficiente?
El Robots Exclusion Protocol, formalizado en septiembre de 2022 mediante el RFC 9309, establece un mecanismo para comunicar a los crawlers qué recursos pueden recorrer.

El protocolo depende de la cooperación del cliente y no constituye un mecanismo de autorización de acceso. Los operadores de sitios web pueden complementar estas directivas con controles de seguridad adicionales:

- Rate limiting por IP, ASN o fingerprint.
- Identificación de bots mediante JA3/JA4 y análisis de comportamiento.
- WAF y mecanismos de Bot Management.
- Proof of Work y desafíos de navegador.
- Honeypots, tarpits y laberintos de contenido.
- La identificación basada exclusivamente en el User-Agent resulta insuficiente, dado que este puede modificarse fácilmente.

### Riesgos y limitaciones

Una implementación incorrecta de estas técnicas podría terminar generando una denegación de servicio contra el propio sitio protegido.

Mantener miles de conexiones abiertas o generar páginas dinámicamente también consume recursos del servidor. Es conveniente aislar estas funcionalidades de la infraestructura productiva, establecer límites de consumo y excluir a los crawlers legítimos para evitar consecuencias sobre el posicionamiento SEO.

Tampoco existe garantía de que el contenido artificial termine incorporándose al entrenamiento de los modelos. Los crawlers pueden implementar límites de profundidad, deduplicación de contenido y mecanismos para identificar laberintos.

Desde el punto de vista de la ciberseguridad, el aspecto más interesante de estas tecnologías es su capacidad para convertir una actividad automatizada indeseada en una fuente de inteligencia sobre amenazas (Threat Intelligence). Cada interacción con un señuelo permite recopilar señales que pueden utilizarse para mejorar la clasificación de bots y alimentar los sistemas de detección.

**La evolución de los tarpits representa una nueva aplicación de Cyber Deception, en la que la inteligencia artificial comienza a utilizarse para detectar y engañar a otros sistemas automatizados.**

