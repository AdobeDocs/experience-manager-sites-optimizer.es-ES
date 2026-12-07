---
title: ¿Cómo se optimiza un sitio web para los agentes de IA personales?
description: Aprenda a ayudar a los agentes de IA personales a acceder, leer y utilizar su sitio web, y a probar su progreso.
role: Developer, User
level: Beginner, Intermediate, Experienced
last-substantial-update: 2026-12-04
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '2331'
ht-degree: 1%
---
# ¿Cómo se optimiza un sitio web para los agentes de IA personales?

Por **Quentin Yacoub**, especialista en SEO/GEO

Para optimizar un sitio web para los agentes de IA personales, asegúrese de que los agentes puedan llegar a sus páginas, leer el contenido clave incluso cuando no ejecuten JavaScript y utilizar los botones y formularios. La lección de la Universidad de ASO llama a este trabajo Optimización de agentes personales (PAO), un nuevo término en lugar de un estándar de la industria. PAO se basa en la optimización de los motores de búsqueda (SEO) y la optimización de los motores generativos (GEO), porque un agente aún tiene que encontrar su sitio primero. Lo que cambia es cómo se mide el éxito: por la tarea que completa el agente, como una reserva o una compra, no por un clic o una cita.

**En esta página**

* [¿Qué es la optimización de agentes personales (PAO)?](#what-is-pao)
* [¿En qué se diferencia PAO de SEO y GEO?](#pao-vs-seo-geo)
* [¿Cómo se asegura de que los agentes puedan llegar a su sitio?](#access)
* [¿Cómo se asegura de que los agentes puedan leer su contenido?](#read)
* [¿Cómo ayuda a los agentes a utilizar sus botones y formularios?](#interact)
* [¿Por dónde empezar?](#where-to-start)
* [¿Cómo puede ayudar AEM Sites Optimizer?](#how-sites-optimizer-helps)
* [Preguntas frecuentes](#faq)
* [Documentación relacionada](#related-documentation)

## Puntos clave

* Los agentes personales no solo leen su sitio. Lo utilizan para finalizar una tarea para alguien, de modo que la tarea completada es la correcta, como una reserva o una compra.
* La mayoría de los problemas se dividen en tres áreas: el agente no puede llegar a la página, no puede ver el contenido o no puede utilizar los botones y formularios.
* El trabajo de accesibilidad ayuda a los agentes y a las personas, pero una buena puntuación de accesibilidad no prueba que los agentes tengan éxito. Pruebe sus recorridos clave con agentes reales.

## ¿Qué es la optimización de agentes personales (PAO)? {#what-is-pao}

Optimización de Agentes Personales (PAO) es el trabajo de hacer su sitio web fácil para que los agentes personales puedan encontrar, acceder, leer y usar, para que puedan completar la tarea que vinieron a hacer. Un agente personal es un asistente de IA que toma un objetivo de una persona, como reservar una tabla o comprar un producto, y lo completa en la web para ellos. El término proviene del presentador de la lección de la Universidad ASO. Es nuevo, y aún no es un estándar en la industria.

PAO es más fácil de seguir en el orden en que trabaja un agente:

1. **Buscar.** El agente encuentra el sitio cuando busca en Internet. Este es el trabajo de SEO y GEO.
1. **Acceso.** El agente llega a sus páginas sin bloqueos, desafíos o callejones sin salida.
1. **Leer.** El agente ve su contenido, incluidos los precios y las fechas.
1. **Interactuar.** Los botones y formularios de búsqueda funcionan para el agente.
1. **Seguimiento.** Se ve qué agentes visitan y dónde fallan.

El acceso, la lectura y la interacción son el núcleo. Lo que cuenta es el resultado al que conducen: una reserva, un registro, una respuesta o una compra.

![Diagrama de optimización de agentes personales en orden. Antes: Encuentra, donde los agentes encuentran su sitio cuando buscan en la web, que es el trabajo de SEO y GEO. Luego el núcleo, tres pasos: Acceso, donde los agentes llegan al sitio sin bloqueos, desafíos o callejones sin salida; Lectura, donde los agentes ven el contenido, los precios y las fechas; e Interacción, donde la búsqueda, los botones y los formularios funcionan para los agentes. El núcleo termina en una tarea finalizada: una reserva, un registro, una respuesta o una compra. Después: haga un seguimiento, donde verá qué agentes visitan y dónde fallan.](assets/how-to-optimize-websites-for-personal-ai-agents/fig-1-pao-in-order.png){width="66%" align="center"}

*En primer lugar se encuentra el sitio, pero los tres pasos principales deciden si el agente completa la tarea.*

## ¿En qué se diferencia PAO de SEO y GEO? {#pao-vs-seo-geo}

PAO no reemplaza SEO ni GEO. Se basa en ellos, porque un agente debe encontrar su sitio y leerlo antes de que pueda actuar. La diferencia es quién utiliza el sitio y lo que obtiene cuando funciona.

| | SEO | GEO | PAO |
|---|---|---|---|
| Quién utiliza el sitio | Motores de búsqueda | Motores generativos | Agentes personales |
| Lo que hacen | Rastree, indexe y clasifique sus páginas | Lea sus páginas y cítelas en una respuesta | Utilizar el sitio para completar una tarea |
| En qué se basa | Páginas que se pueden rastrear e indexar | Contenido legible, estructurado y cotizable | Acceso, funcionamiento de los agentes de interfaz y protocolos de los agentes |
| Lo que ganas | Un clic | Una cita | Una reserva, una compra o un registro |

El trabajo de búsqueda y contenido que ya realiza se transfiere. Lo nuevo es dejar pasar a los agentes y darles una interfaz que puedan operar.

## ¿Cómo se asegura de que los agentes puedan llegar a su sitio? {#access}

El acceso comienza con una decisión: ¿a qué agentes desea dar la bienvenida? Bloquear algunos agentes es una opción válida, siempre y cuando la configuración aplique realmente la elección que ha realizado.

En la experiencia del presentador, el bloqueador más común hoy no es robots.txt. Es la red de entrega de contenido (CDN) o el cortafuegos. OpenAI también indica que los firewalls pueden [bloquear o interrumpir su explorador en la nube](https://developers.openai.com/commerce/agent-access). Tres situaciones para comprobar:

| Lo que se interpone en el camino | Qué hacer |
|---|---|
| **Un desafío de bots.** Un desafío CAPTCHA o JavaScript detiene el explorador del agente antes de que se cargue la página. | Permita que los agentes sean bienvenidos a través de su CDN y cortafuegos. |
| **Valor predeterminado que no eligió.** Desde el 15 de septiembre de 2026, [los nuevos dominios Cloudflare bloquean bots clasificados como Agente o Formación en páginas que muestran anuncios](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/), mientras que los bots de búsqueda permanecen permitidos. Los clientes pueden cambiar la configuración. | Compruebe la configuración de bots de IA de su CDN. |
| **Regla para un nombre que nadie envía.** Algunos agentes personales navegan con un agente de usuario normal de Chrome, por lo que las reglas de robots.txt escritas para el nombre de un agente no se les da cuenta. | No confíe solo en robots.txt. |

### Comprobación rápida: buscar agentes en los registros

Esta es una solicitud real del agente Dots de OpenAI, tomada de los registros del sitio de prueba del presentador en noviembre de 2026:

```text
GET /barista-one -> 200
User-Agent: Mozilla/5.0 (X11; Linux x86_64) ... Chrome/156.0.0.0 Safari/537.36
Signature-Agent: "https://chatgpt.com"
```

El agente de usuario tiene el aspecto de un navegador Chrome normal en Linux, por lo que una regla que busque un nombre de bot de OpenAI no coincidiría con él. El encabezado `Signature-Agent` es lo que lo delata: OpenAI [documentos](https://developers.openai.com/commerce/agent-access) que las solicitudes del explorador de nube de ChatGPT pueden llevar una firma con este encabezado. A continuación, compruebe el código de estado que devolvió el sitio. 200 significa que el agente lo superó. Un 403 significa que estaba bloqueado.

## ¿Cómo se asegura de que los agentes puedan leer su contenido? {#read}

Una vez que un agente entra, tiene que ver tu contenido. Algunos agentes leen primero HTML sin procesar, sin ejecutar JavaScript. Si la página carga contenido clave, como el precio, con JavaScript, ese HTML puede ser un shell vacío:

```html
<body>
  <div id="root"></div>
  <script src="/app.js"></script>
</body>
```

Para un agente que solo lee este HTML, la página no tiene producto, ni precio ni botón. En la prueba del presentador, Meta Muse tardó el doble en encontrar un precio que fuera cargado por JavaScript.

Para que el contenido sea legible:

* **Procesar páginas clave en el servidor o usar páginas estáticas,** para que el contenido esté en HTML desde el principio.
* **Mantenga visible el contenido de las claves sin iniciar sesión, sin un muro de cookies o sin intersticiales** delante de él.
* **Use encabezados claros y escriba precios y fechas como texto** para que los detalles sean fáciles de encontrar.

## ¿Cómo ayuda a los agentes a utilizar sus botones y formularios? {#interact}

Para actuar, los agentes que gestionan un explorador leen el árbol de accesibilidad de la página. Esta es la estructura que utilizan los lectores de pantalla: la función de cada elemento, como un botón o un cuadro de texto, y su nombre, como &quot;Agregar al carro de compras&quot;. Esto hace que la accesibilidad sea la apuesta más segura y ayuda a las personas en primer lugar.

Los nombres deben coincidir con lo que hace cada botón. En la prueba del presentador con cuatro agentes personales en noviembre de 2026, cada agente tenía que agregar un producto al carro de compras:

* **Nombres intercambiados.** Cuando el botón del carro de compras se llamaba &quot;Agregar a la lista de deseos&quot; y el botón de la lista de deseos &quot;Agregar al carro de compras&quot;, los agentes hacían clic primero en la lista de deseos en 5 de 10 ejecuciones. Los cinco aún tienen el producto en el carro de compras, pero en un botón Pagar o Eliminar, un clic incorrecto no se puede deshacer.
* **No hay nombres.** Cuando los botones de icono no tenían ningún nombre, los agentes hicieron clic en la lista de deseos primero en 0 de 12 ejecuciones.

Es una pequeña prueba, pero la lección es clara: un nombre equivocado puede ser peor que no tener nombre. Un nombre perdido no es la solución, sin embargo. Los agentes pueden adivinar a partir de un icono, pero los lectores de pantalla no pueden.

![Diagrama ilustrativo de dos botones de icono, un carro y un corazón, con tres nombres diferentes en el código que leen los agentes. Nombres intercambiados: el botón del carro se llama Añadir a la lista de deseos y el botón del corazón Añadir al carro de compras. En la prueba del presentador, los agentes hicieron clic en la lista de deseos primero en 5 de 10 ejecuciones. Sin nombres: ninguno de los botones tiene nombre y los agentes hicieron clic primero en la lista de deseos en 0 de 12 ejecuciones, pero los lectores de pantalla no pueden adivinar el nombre de un botón a partir de su imagen. Nombres que coinciden: el botón del carro se llama Agregar al carro y el botón del corazón Agregar a la lista de deseos, que funciona para agentes y lectores de pantalla.](assets/how-to-optimize-websites-for-personal-ai-agents/fig-3-wrong-label.png){width="66%" align="center"}

*Un nombre incorrecto puede inducir a error a un agente más de que no tenga nombre, y sólo funciona un nombre coincidente para los lectores de pantalla.*

Hay otras tres cosas que pueden interferir:

* **Botones de solo icono.** Asigne a cada botón y vínculo un nombre claro que coincida con lo que hace.
* **ventanas emergentes.** En el análisis de rendimiento WebMCP del presentador en octubre de 2026, un banner de cookie bloqueó Gemini. Mantenga las ventanas emergentes alejadas de los botones que necesitan los agentes.
* **Forms sin etiquetas.** Los campos sin etiqueta visible hacen que el agente tenga dudas sobre qué escribir. Asigne a cada campo una etiqueta visible.

Tenga en cuenta un límite: las puntuaciones de accesibilidad comprueban los requisitos previos, no los resultados. Una buena puntuación muestra que los conceptos básicos están establecidos, no que un agente pueda finalizar la tarea. Pruebe sus recorridos clave con agentes reales.

## ¿Por dónde empezar? {#where-to-start}

1. **Comprobar acceso.** Asegúrese de que los agentes puedan llegar a su sitio sin bloques de CDN, desafíos de bots o contenido solo de JavaScript.
1. **Probar recorridos de claves.** Ejecute sus tareas más importantes con agentes reales y vea dónde se quedan atascados. Las correcciones de accesibilidad eliminan muchos bloqueadores.
1. **Experimento y luego medición.** Pruebe lo que aún no está probado, como las versiones Markdown de sus páginas, lms.txt o WebMCP, y mida lo que cada una trae.
1. **Rastrear agentes.** Combine análisis, archivos solo de agente y registros de CDN. Ninguno de ellos ve todo por sí solo.

Los agentes cambian rápidamente, por lo que debe seguir probando qué funciona en el sitio.

## ¿Cómo puede ayudar AEM Sites Optimizer? {#how-sites-optimizer-helps}

AEM Sites Optimizer puede ayudarle con varios de estos pasos, desde solucionar problemas de accesibilidad hasta probar la preparación del sitio para agentes personales.

### Oportunidad de problemas de accesibilidad

La [oportunidad de problemas de accesibilidad](https://experienceleague.adobe.com/es/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues) encuentra problemas de accesibilidad en todo el sitio y asigna cada uno de ellos a las Directrices de accesibilidad del contenido web (WCAG). Para cada problema, muestra la guía, el impacto en los usuarios, los elementos que fallan y dónde aparecen en la página, con sugerencias generadas por IA en **Cómo solucionar el problema**. La implementación de correcciones requiere automáticamente Sites Optimizer Ultimate. De lo contrario, **Solicitar aprobación** enviará un correo electrónico al administrador del sitio de AEM con los detalles de la corrección.

### Optimización de agentes personales (beta)

La optimización de agentes personales está disponible en versión beta para clientes de innovación conjunta. Muestra qué agentes personales visitan el sitio y dónde fallan, puntúa la preparación del sitio haciendo que un agente real pruebe las tareas clave y sugiere una solución para cada problema que encuentra. La ficha **Preparación** divide la puntuación en las mismas áreas que cubre este artículo: Acceso, Lectura e Interacción, además de una puntuación de **Prueba del agente**.

![La página Optimización de Agente Personal en AEM Sites Optimizer, en la ficha Preparación, para el sitio de demostración frescopa.coffee, marcó Datos de ejemplo. Una puntuación de preparación de 51 de 100 se obtiene de una prueba realizada por Muse con 5 tareas el 12 de noviembre de 2026. La puntuación se divide en Acceso 14,4 de 25, Lectura 15,5 de 25, Interacción 6,2 de 25 y Prueba del agente 15 de 25. Una nota indica que Muse completó 2 de 5 tareas en la última prueba, con un vínculo a 19 correcciones de alta prioridad.](assets/how-to-optimize-websites-for-personal-ai-agents/how-to-optimize-websites-for-personal-ai-agents-01-pao-readiness.png){align="center"}

*La pestaña Preparación en la Optimización de agente personal (beta). frescopa.coffee es el sitio de demostración de Adobe, y los números son datos de ejemplo. [Ver la captura de pantalla](assets/how-to-optimize-websites-for-personal-ai-agents/how-to-optimize-websites-for-personal-ai-agents-01-pao-readiness.png).*

Para ver qué tan listo está su sitio para agentes personales, ejecute la [comprobación gratuita en sitesoptimizer.live](https://sitesoptimizer.live/). Introduzca su dominio; no es necesario iniciar sesión.

## Preguntas frecuentes {#faq}

### ¿Puedes dejar entrar a los agentes personales sin dejar entrar a todos los bots?

Sí, si su CDN o cortafuegos puede comprobar quién pregunta. Debido a que algunos agentes utilizan un agente de usuario de explorador normal, una regla basada en el agente de usuario no puede excluirlos. Algunos agentes firman sus solicitudes con la autenticación de bots web, una firma que su CDN puede verificar. OpenAI, por ejemplo, [documentos](https://developers.openai.com/commerce/agent-access) que permiten firmar solicitudes desde el explorador de nube de ChatGPT, y que Akamai, Cloudflare, HUMAN y Vercel verifican esas firmas automáticamente. Cloudflare también le permite [administrar el tráfico de IA por categoría](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/): búsqueda, agente y capacitación.

### ¿Necesita lms.txt o WebMCP?

No necesariamente. Ambos valen la pena probarlos, pero ninguno de los dos está probado todavía. [llms.txt](https://llmstxt.org/) es una propuesta para un archivo Markdown que ayuda a los agentes a usar un sitio web, y también sugiere ofrecer versiones Markdown de sus páginas. [WebMCP](https://webmachinelearning.github.io/webmcp/) es un borrador de la API de JavaScript de un grupo de la comunidad W3C que permite que un sitio web ofrezca sus características a los agentes como herramientas a las que pueden llamar. Trate ambos como experimentos: añada uno y mida los cambios.

## Documentación relacionada {#related-documentation}

* [Introducción a AEM Sites Optimizer](https://experienceleague.adobe.com/es/docs/experience-manager-sites-optimizer/content/documentation/basics)
* [Oportunidad de problemas de accesibilidad](https://experienceleague.adobe.com/es/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)
* [Directrices de accesibilidad del contenido web (WCAG) 2.1](https://www.w3.org/TR/WCAG21/)
* [Documentación para desarrolladores de OpenAI: acceso de agente](https://developers.openai.com/commerce/agent-access)
* [Cloudflare changelog: nuevas opciones para administrar el tráfico de IA](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/)
* [La propuesta llms.txt](https://llmstxt.org/)
* [Especificación de borrador de WebMCP](https://webmachinelearning.github.io/webmcp/)

## Acerca del autor

**Quentin Yacoub**, especialista en SEO/GEO

Quentin Yacoub es un especialista en SEO y GEO que trabaja como experto en dominios con el equipo de ingeniería detrás de AEM Sites Optimizer.
