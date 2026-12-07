---
title: ¿Qué es un agente de IA personal?
description: Aprenda cómo los agentes de IA personales encuentran, leen y actúan en las páginas web y cómo preparar su sitio web para ellos.
role: Developer, User
level: Beginner, Intermediate, Experienced
doc-type: Technical Video
duration: 383
last-substantial-update: 2026-12-04
jira: KT-23353
hide: true
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '1833'
ht-degree: 1%
---
# ¿Qué es un agente de IA personal? {#personal-ai-agent-overview}

Por **Quentin Yacoub**, especialista en SEO/GEO

>[!VIDEO](https://video.tv.adobe.com/v/3509216/?captions=spa&learn=on&enablevpops)

Un agente de IA personal es un asistente de IA que toma un objetivo de una persona y lo completa en la web para ella. Utiliza su propio explorador para buscar, hacer clic en y rellenar formularios, y sigue funcionando después de que la persona cierra la aplicación. A diferencia de un bot de chat, que lee sus páginas para responder a una pregunta, un agente opera su sitio, por lo que necesita una interfaz que pueda utilizar. Hacer que sus páginas sean accesibles es la forma más práctica de prepararse, y las mismas correcciones también ayudan a las personas.

**En esta página**

* [¿Qué es un agente de IA personal?](#what-is-a-personal-ai-agent)
* [¿Con qué rapidez adoptan la gente agentes personales?](#adoption)
* [¿En qué se diferencia un agente personal de un bot de chat de IA?](#agent-vs-chatbot)
* [¿Cómo utiliza un agente personal su sitio web?](#how-agents-use-your-site)
* [¿Por qué importa la accesibilidad para los agentes de IA?](#why-accessibility-matters)
* [¿Cómo puede saber cuándo los agentes visitan el sitio?](#detecting-agents)
* [¿Cómo puede ayudar AEM Sites Optimizer?](#how-sites-optimizer-helps)
* [Preguntas frecuentes](#faq)
* [Documentación relacionada](#related-documentation)

## Puntos clave

* Los agentes personales actúan en nombre de una persona. No solo responden a preguntas, sino que buscan, hacen clic y rellenan formularios en el sitio.
* Los agentes que gestionan un explorador dependen de la estructura de la página, el mismo árbol de accesibilidad que utilizan los lectores de pantalla. Nombres claros, formularios etiquetados y un diseño estable facilitan las tareas a los agentes y a las personas.
* No hay una sola señal que muestre cada visita de agente. La combinación de registros de CDN, solicitudes firmadas, agentes de usuario, señalizaciones de página y archivos solo de agente ofrece una mejor estimación.

## ¿Qué es un agente de IA personal? {#what-is-a-personal-ai-agent}

Un agente de IA personal es un asistente que actúa para una persona. Le das un objetivo, como &quot;encontrar una máquina de café expreso por debajo de 300 dólares con buenas críticas y comprarla&quot;, y funciona a través de los pasos en la web hasta que se hace el trabajo.

Cuatro rasgos diferencian a un agente personal de otras herramientas de IA:

* **Se necesita un objetivo, no solo una pregunta.** La persona describe un resultado, no una búsqueda.
* **Utiliza un explorador real.** El agente se ejecuta en su propio equipo en la nube, donde busca, hace clic y rellena formularios.
* **Siempre está activado.** Funciona después de que la persona cierre la aplicación y pueda ejecutar tareas según una programación.
* **Pregunta antes de actuar.** Reservas, pagos y mensajes esperan la aprobación de la persona.

Algunos ejemplos conocidos son Muse de Meta, Dots de OpenAI y Grok Bot.

## ¿Con qué rapidez adoptan la gente agentes personales? {#adoption}

Hasta hace poco, agentes como estos eran en su mayoría herramientas para usuarios técnicos. En otoño de 2026, las versiones para consumidores llegaron rápidamente a grandes audiencias:

* **Muse:** Más de 10 millones de personas en Estados Unidos y Canadá instalaron Muse después de que estuviera disponible el 8 de septiembre de 2026, dijo el CEO de Meta, Mark Zuckerberg, en la llamada de ganancias de la compañía [21 de octubre](https://finance.yahoo.com/technology/ai/articles/mark-zuckerberg-says-over-10-183219964.html). Eso son unas seis semanas.
* **Puntos:** OpenAI [presentó Dots](https://openai.com/index/introducing-dots/) el 29 de septiembre de 2026. El 11 de octubre, Thibault Sottiaux de OpenAI publicó que 1 millón de puntos estaban corriendo para sus usuarios. Esa cifra cuenta agentes, no personas únicas.
* **Bot Grok:** Bot Grok alcanzó los 800.000 usuarios semanales pagados en octubre, más del doble en un mes, según Gwynne Shotwell en la llamada de ganancias de tercer trimestre de 2026 de SpaceX el 20 de octubre.

## ¿En qué se diferencia un agente personal de un bot de chat de IA? {#agent-vs-chatbot}

Un bot de chat responde preguntas mientras hablas con él. Un agente personal completa las tareas en segundo plano. Esa diferencia cambia lo que cada uno necesita de su sitio web.

| | bot de chat AI | Agente personal |
|---|---|---|
| Lo que le das | Una pregunta | Un objetivo o un trabajo permanente |
| Cuando funciona | Mientras charlas con él | En segundo plano, incluso con la aplicación cerrada |
| Qué hace con el sitio | Lee páginas y las cita en una respuesta | Busca, hace clic y rellena formularios |
| Lo que necesita de su sitio | Contenido que puede leer | Una interfaz que pueda funcionar |

Algunos bots de chat ya podían navegar por la web, por ejemplo el modo de agente ChatGPT o Perplexity Comet. Lo novedoso es que los agentes personales actúan por su cuenta, en segundo plano, sin que la persona observe cada paso.

## ¿Cómo utiliza un agente personal su sitio web? {#how-agents-use-your-site}

Una visita típica del agente tiene cuatro pasos, y cada uno puede romperse.

1. **Buscar.** El agente encuentra su sitio, a menudo a través de un motor de Búsqueda por IA, antes de que llegue a sus páginas.
1. **Leer.** Normalmente carga la página en el explorador, como lo haría una persona. Algunos agentes también pueden recuperar únicamente la HTML sin procesar.
1. **Act.** Utiliza la estructura de la página para buscar el botón o campo derecho, luego hace clic en y escribe.
1. **Confirmar.** Para cualquier cosa delicada, como un pago, le devuelve el control a la persona.

Puntos comunes de error:

* **Acceso bloqueado.** Un desafío de cortafuegos o bots puede detener el agente antes de que se cargue la página.
* **Contenido oculto.** El contenido que aparece solo después de que se ejecute JavaScript es invisible para un agente que solo ha recuperado el HTML sin procesar.
* **No borrar la estructura.** Un botón de icono sin un nombre accesible, como un atributo `aria-label` que falta, no permite al agente saber qué hace el botón. Puede hacer clic en el incorrecto.

![Diagrama de la visita de un agente personal en cuatro pasos. Buscar: encuentra su sitio, a menudo a través de un motor de Búsqueda por IA. Lectura: carga la página en el explorador o recupera el HTML sin procesar. Act: utiliza la estructura de página para encontrar el botón o campo correcto. Confirmar: entrega pasos confidenciales, como el pago, a la persona. El paso Leer puede fallar cuando un desafío de cortafuegos o de bots bloquea el agente o cuando el contenido solo aparece después de que se ejecute JavaScript. El paso Act puede fallar cuando un botón de icono no tiene un nombre accesible.](assets/what-is-a-personal-ai-agent/fig-1-agent-visit.png){width="66%" align="center"}

*Una visita del agente tiene cuatro pasos. La mayoría de los errores se producen mientras lee la página o intenta actuar en ella.*

[Ver diagrama de tamaño completo](assets/what-is-a-personal-ai-agent/fig-1-agent-visit.png)

## ¿Por qué importa la accesibilidad para los agentes de IA? {#why-accessibility-matters}

Cuando una persona ve una página, un agente que gestiona un explorador lee el árbol de accesibilidad. Esta es la versión estructurada de la página que utilizan los lectores de pantalla: la función de cada elemento, como encabezado, cuadro de texto o botón, y su nombre, como &quot;Correo electrónico&quot; o &quot;Reservar una llamada&quot;. Si esos nombres no aparecen o son vagos, el agente tiene que adivinar.

![Diagrama ilustrativo de un formulario mostrado de dos maneras. Lo que ve una persona: un formulario con el encabezado Reservar una demostración, un campo de correo electrónico y un botón rojo Reservar una llamada. Lo que lee el agente: el árbol de accesibilidad para el mismo formulario, que enumera una región principal, un encabezado denominado Reservar una demostración, un cuadro de texto denominado Correo electrónico y un botón denominado Reservar una llamada.](assets/what-is-a-personal-ai-agent/fig-3-accessibility-tree.png){align="center"}

*El mismo formulario que lo ve una persona y que lo lee un agente.*

[Ver diagrama de tamaño completo](assets/what-is-a-personal-ai-agent/fig-3-accessibility-tree.png)

Cuatro áreas importan más:

| Prioridad | Lo que significa |
|---|---|
| Borrar nombres | Utilice vínculos y botones reales, etiquetados para lo que realmente hacen. |
| Nada en el camino | Evite los elementos emergentes y las paredes de cookies que ocultan contenido. |
| Un diseño estable | El contenido que cambia mientras se carga puede hacer que un agente haga clic en el elemento incorrecto. |
| Formularios etiquetados | Asigne a cada campo una etiqueta visible para que el agente sepa qué escribir. |

Este trabajo no es solo para los agentes. Las mismas correcciones facilitan el uso del sitio para usuarios, incluidas las personas que utilizan lectores de pantalla y otra tecnología de asistencia.

## ¿Cómo puede saber cuándo los agentes visitan el sitio? {#detecting-agents}

Detectar agentes personales es más difícil de lo que parece. La mayoría no se identifican, navegan desde equipos en la nube que parecen visitantes normales y las etiquetas de análisis las pasan por alto o las cuentan como personas.

No hay una sola señal que vea cada agente, así que combine varios:

| Señal | Qué puede mostrar |
|---|---|
| Registros de CDN | Cada solicitud, incluidos los rastreadores de IA que nunca ejecutan JavaScript |
| Solicitudes firmadas | Agentes que firman sus solicitudes con Autenticación de bots web. Abra [documentos](https://developers.openai.com/commerce/agent-access) de OpenAI para determinadas solicitudes del explorador de nube de ChatGPT. |
| Agentes de usuario | Agentes que se nombran a sí mismos en la cadena user-agent |
| Señalizaciones de página | Agentes que cargan la página en un explorador y ejecutan etiquetas, como Adobe Analytics |
| Archivos solo de agente | Solicitudes de archivos realizadas para agentes, como `llms.txt` o versiones Markdown de páginas. La gente rara vez solicita estos, por lo que son una señal fuerte. |

Cada señal tiene puntos ciegos. Juntos, le proporcionan una estimación de la actividad de cada agente.

![Diagrama que agrupa cinco formas de detectar las visitas de los agentes según el lugar en el que cada uno observa la visita. En la propia solicitud: la cadena user-agent, cuando un agente se nombra a sí mismo, y una firma de autenticación de bots web, que agregan algunos agentes. En sus servidores y CDN: Registros de CDN, que registran cada solicitud, incluidas las rastreadores de IA que nunca ejecutan JavaScript y las solicitudes de archivos solo de agente, como las versiones de las páginas lms.txt o Markdown. En el explorador: señalizaciones de página, como Adobe Analytics, que solo ven visitantes que cargan la página y ejecutan sus etiquetas. Una nota indica que cada señal tiene puntos ciegos y juntos calculan las visitas de cada agente.](assets/what-is-a-personal-ai-agent/fig-2-detection-signals.png){width="66%" align="center"}

*Cada señal ve visitas de agentes desde un lugar diferente. Ninguno de ellos ve todos los agentes.*

[Ver diagrama de tamaño completo](assets/what-is-a-personal-ai-agent/fig-2-detection-signals.png)

## ¿Cómo puede ayudar AEM Sites Optimizer? {#how-sites-optimizer-helps}

AEM Sites Optimizer puede detectar problemas de accesibilidad en todo el sitio y sugerir correcciones basadas en las Directrices de accesibilidad del contenido web (WCAG). La lección de ASO University también indica que Sites Optimizer ofrece un tablero que rastrea a los agentes personales que visitan su sitio y las tareas que vienen a hacer.

### Oportunidad de problemas de accesibilidad

La [oportunidad de problemas de accesibilidad](https://experienceleague.adobe.com/es/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues) enumera cada problema con su directriz WCAG, su impacto en los usuarios, los elementos que generan errores y dónde aparecen en la página. Las sugerencias generadas por IA aparecen en **Cómo solucionar el problema**. La implementación de correcciones requiere automáticamente Sites Optimizer Ultimate; de lo contrario, **Solicitar aprobación** se lo notificará al administrador del sitio de AEM. Compruebe la documentación actual para ver los requisitos del sitio antes de aplicar los cambios.

## Preguntas frecuentes {#faq}

### ¿Debería bloquear a los agentes personales?

Esa es una decisión empresarial, pero revísela deliberadamente. Un desafío de cortafuegos o de bots configurado para bots no deseados también puede impedir que un agente complete una tarea para un cliente real antes de que se cargue la página.

### ¿Garantiza un sitio accesible que los agentes completen sus tareas?

No. La accesibilidad elimina los obstáculos comunes, como los botones sin nombre y los campos sin etiqueta, pero un agente puede seguir bloqueado en el nivel de red o perderse contenido que solo se carga con JavaScript. Los agentes también le entregan a la persona pasos sensibles, como el pago.

## Documentación relacionada {#related-documentation}

* [Introducción a AEM Sites Optimizer](https://experienceleague.adobe.com/es/docs/experience-manager-sites-optimizer/content/documentation/basics)
* [Oportunidad de problemas de accesibilidad](https://experienceleague.adobe.com/es/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)
* [Directrices de accesibilidad del contenido web (WCAG) 2.1](https://www.w3.org/TR/WCAG21/)
* [Documentación para desarrolladores de OpenAI: acceso de agente](https://developers.openai.com/commerce/agent-access)
* [¿Qué es Poppy: el protocolo de agente personal?](what-is-poppy-the-personal-agent-protocol.md)
* [Qué es WebMCP](what-is-webmcp.md)

## Acerca del autor

**Quentin Yacoub**, especialista en SEO/GEO

Quentin Yacoub es un especialista en SEO y GEO que trabaja como experto en dominios con el equipo de ingeniería detrás de AEM Sites Optimizer.
