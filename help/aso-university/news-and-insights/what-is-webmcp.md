---
title: Qué es WebMCP
description: Descubra cómo WebMCP permite que los agentes de IA personales utilicen las herramientas del sitio web directamente, en qué se diferencia de MCP y cómo prepararse para las interacciones impulsadas por el agente.
role: Developer, User
level: Beginner, Intermediate, Experienced
doc-type: Technical Video
duration: 418
last-substantial-update: 2026-12-04
jira: KT-23352
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '2141'
ht-degree: 0%
---
# Qué es WebMCP

Por **Quentin Yacoub**, especialista en SEO/GEO

>[!VIDEO](https://video.tv.adobe.com/v/3509207/?captions=spa&learn=on&enablevpops)

WebMCP es un estándar web propuesto que permite a una página web publicar herramientas a las que los agentes personales pueden llamar directamente, en lugar de
hacer clic en la página como lo haría una persona. Se está incubando en la comunidad de aprendizaje automático web del W3C
Grupo y sigue siendo experimental. Actualmente funciona en exploradores basados en Chromium a través de pruebas de origen y en el ChatGPT
explorador integrado de la aplicación de escritorio. Para la mayoría de los sitios, el mejor lugar para comenzar es un sitio accesible y una herramienta de solo lectura
en su búsqueda o filtro más útil. En AEM Sites Optimizer, la variable
La oportunidad [WebMCP Integration](https://sitesoptimizer.live/opportunities/webmcp-integration), en versión beta, recomienda
Herramientas WebMCP para las páginas en las que es más probable que aterricen los agentes personales.

## Puntos clave

* WebMCP permite que una página le diga a los agentes personales qué acciones ofrece, para que un agente pueda llamar a una herramienta en lugar de adivinar su camino
a través de la interfaz.
* WebMCP se ejecuta en el explorador del visitante y complementa a MCP, que conecta las plataformas de IA con sus servidores.
* Las herramientas de solo lectura son el punto de partida más seguro. Cualquier herramienta que cambie algo debe pedirle a la persona que lo confirme.
* WebMCP es experimental y el soporte es primero Chromium, por lo que un sitio accesible todavía importa más.

## ¿Por qué los agentes personales luchan con los sitios web hoy en día?

Los agentes personales ya no solo responden preguntas. Buscan, comparan productos y reservan cosas para la gente que los usa,
en sitios web diseñados para ojos humanos. Para utilizar una página, un agente suele mirar las capturas de pantalla y lee la página
código, o lee el árbol de accesibilidad, la versión estructurada de la página que utilizan los lectores de pantalla. Entonces, funciona
el control que se va a utilizar, los clics, los desplazamientos, la comprobación de la página de nuevo y las repeticiones.

Cada uno de esos pasos toma tiempo y cuesta dinero para correr, y cada uno es una oportunidad de obtener algo mal. Una lectura errónea
un filtro o un menú oculto pueden ser suficientes para que falle toda la tarea.

## ¿Qué es WebMCP?

WebMCP permite que una página web publique herramientas a las que los agentes personales pueden llamar directamente. Una herramienta es una función que el sitio ya conoce
Obtenga información sobre cómo ejecutar, como una búsqueda de productos, descrita de una manera que un modelo de IA pueda comprender.

WebMCP es un estándar propuesto, no terminado. El grupo W3C Web Machine Learning Community Group lo está incubando como
un estándar web abierto. En la práctica, permite que su interfaz funcione como una API para agentes personales sin tener que crear y
mantenga uno separado.

## ¿Qué cambia cuando una página ofrece una herramienta?

Tomemos un ejemplo: un agente personal que compra zapatillas de running en talla 42 bajo $120.

| Sin WebMCP | Con WebMCP |
|---|---|
| El agente personal carga la página, encuentra los filtros, hace clic en un tamaño y luego en un precio, desplaza los resultados y vuelve a comprobar la página. | La página indica al agente que tiene una herramienta llamada `search_products`. El agente lo llama una vez con una consulta, un tamaño y un precio máximo. |
| Cada paso depende del agente personal que interprete una interfaz creada para las personas. | El agente obtiene resultados estructurados: nombres de productos, precios y stock. |

La tarea es la misma. La diferencia es que el agente personal pide al sitio exactamente lo que necesita en lugar de trabajar
a través de la página, un clic a la vez.

## ¿Qué le dice una herramienta WebMCP a un agente personal?

Una herramienta WebMCP proporciona al agente personal tres tipos de información:

* **Un nombre y una descripción.** La descripción se escribe para un modelo, no para una persona. Funciona como un meta
descripción de IA: el agente personal la lee para decidir si la herramienta se ajusta a la tarea.
* **Parámetros.** Una definición estructurada de lo que el agente personal puede pedir, como una consulta de búsqueda, un tamaño o un máximo
precio.
* **Sugerencias de seguridad.** Una herramienta puede declarar que solo lee datos, por lo que los agentes personales pueden llamarlo sin preguntar a la persona
primero. Una herramienta que registra, compra o envía algo debe marcarse como consecuente y pedir a la persona que lo confirme.
Los agentes tratan estas sugerencias como afirmaciones hechas por el sitio, no como prueba, y siguen aplicando su propia confirmación
reglas.

Los desarrolladores declaran las herramientas en JavaScript. Chrome también admite una opción declarativa que convierte un formulario de HTML existente
en una herramienta; el explicador de W3C sigue describiendo ese enfoque basado en formularios como en exploración.

## ¿En qué se diferencia WebMCP de MCP?

MCP, el Protocolo de contexto de modelo, conecta una plataforma de IA al servidor de un servicio. WebMCP introduce herramientas en la página web
sí mismo.

| | MCP | WebMCP |
|---|---|---|
| Dónde se ejecuta | En sus servidores, conectado a una plataforma de IA | En la página web, en el explorador del visitante |
| Qué reutiliza | Una integración independiente que puede crear y mantener | El código del sitio ya se está ejecutando |
| Inicio de sesión y estado del usuario | Gestionado por la propia integración | La sesión en la que el visitante ya ha iniciado sesión |
| Lo que ve la persona | Una conversación con la aplicación de IA | La página se actualiza cuando funciona el agente personal |

Los dos no son rivales. WebMCP está diseñado para complementar el MCP, no para reemplazarlo, y un sitio puede admitir ambos.

## ¿Para qué puede utilizar WebMCP?

Ayuda a pensar en dos direcciones: de la lectura de datos a la acción y de lo simple a lo complejo.

| Nivel | Ejemplos | Herramienta de ejemplo | Lo que se necesita |
|---|---|---|---|
| Empiece aquí: búsqueda de contenido | Blog, sitio de noticias, documentos de ayuda | `search_news(query)` | Sólo lectura. Un índice estático del contenido puede ser suficiente. |
| Acciones ligeras | Formulario de cliente potencial o contacto, solicitud de presupuesto | `request_quote(name, email, need)` | Envía información pero no compra ni reserva. |
| Datos activos | Búsqueda de productos con filtros, niveles de stock y fechas de apertura | `search_products(query, size, maxPrice)` | Solo lectura, pero necesita sus API activas. |
| Flujos de alto riesgo | Carro de compras, reserva, acciones de cuenta, cierre de compra | `checkout(cartId)` | Una sesión iniciada y una confirmación explícita. A menudo, el pago se devuelve a la persona o a un protocolo comercial específico. |

Cuanto más avance hacia las acciones, los usuarios conectados y el pago, más atención necesitará una herramienta.

## ¿Cuánto ayuda WebMCP a los agentes personales?

El equipo de Forms de Adobe Experience Manager (AEM) ejecutó un análisis de rendimiento controlado en octubre de 2026 en una muestra de ventajas
aplicación. En comparación con los clics y la escritura con scripts, completar el formulario con las herramientas WebMCP requería lo siguiente:

* **85% menos tiempo de ejecución:** una mediana de 4,25 segundos en lugar de 28,09 segundos.
* **71 % menos de pasos:** 5 interacciones en lugar de 17.

La prueba abarcó 6 escenarios con 3 ejecuciones cada uno, utilizó datos sintéticos y excluyó el tiempo que un modelo dedica a pensar. It
es un formulario de muestra en una prueba controlada, no una medida de los resultados en un sitio activo. Muestra la dirección: a
una herramienta estructurada es más fácil de usar para un agente personal que una página creada para los ojos humanos.

## ¿Dónde está WebMCP hoy?

WebMCP ha pasado de una propuesta a un uso real en aproximadamente un año:

* **Agosto de 2025:** ingenieros de Microsoft y Google publican el primer explicador de WebMCP.
* **Septiembre de 2025:** el grupo W3C Web Machine Learning Community Group agrega WebMCP a su carta, para que pueda desarrollarse como un
abra web standard.
* **25 de agosto de 2026:** OpenAI anuncia compatibilidad con WebMCP en la aplicación de escritorio ChatGPT.

Asistencia a partir de noviembre de 2026:

| Explorador o agente personal | Estado |
|---|---|
| Google Chrome | Prueba de origen de Chrome 149. Los desarrolladores también pueden activar WebMCP localmente con un indicador de Chrome. |
| Microsoft Edge | Prueba de origen de Edge 150. |
| Aplicación de escritorio ChatGPT | En el navegador integrado de la aplicación, ChatGPT Work y Codex pueden descubrir y utilizar las herramientas WebMCP de una página, que OpenAI llama herramientas del sitio. |
| Firefox | La [posición](https://github.com/mozilla/standards-positions/issues/1412) de Mozilla es neutral. |
| Safari | WebKit [se opone](https://github.com/WebKit/standards-positions/issues/670) a la propuesta. |

## ¿Qué debe tener en cuenta antes de adoptar WebMCP?

* **WebMCP es experimental.** El borrador de la especificación aún se está revisando y la API puede cambiar de nuevo.
* **La compatibilidad es limitada.** Hoy en día funciona principalmente en navegadores basados en Chromium y en la aplicación de escritorio ChatGPT integrada
explorador.
* **Es un protocolo entre varios.** Los agentes personales también utilizan el MCP, el Universal Commerce Protocol (UCP) y el Agentic
Commerce Protocol (ACP), y aún no está claro cuáles serán los agentes más confiables.
* **Las acciones requieren atención.** Las herramientas que tocan carros de compras, reservas o cuentas necesitan sesiones con sesión iniciada, pasos de confirmación y
una revisión de seguridad adecuada.
* **Las llamadas a herramientas no aparecen como tales en los registros del servidor.** Se ejecuta una herramienta en el explorador del visitante. Es posible que el servidor vea
las solicitudes que realiza una herramienta a sus API, pero nada las marca como una llamada a la herramienta de un agente personal. Para medir el uso, registre cada
invoque como evento de analytics.
* **Primero viene la accesibilidad.** La mayoría de los agentes personales siguen navegando por las páginas como lo hace la gente. WebMCP es un bonus además de un
sitio sólido y accesible, no un reemplazo de uno.

## ¿Por dónde empezar?

1. **Facilita la lectura del sitio para los agentes personales.** Las páginas limpias y accesibles son la base en la que se basa cada agente,
con o sin WebMCP. [Realice una comprobación gratuita](https://sitesoptimizer.live/agent-ready) de cómo pueden llegar los agentes
y lea su sitio.
1. **Pilota una herramienta de solo lectura** en tu búsqueda o filtro más útil. El riesgo es bajo y aprenderá rápidamente
si los agentes personales lo utilizan.
1. **Mida la actividad de un agente personal,** incluyendo las llamadas a la herramienta, para que pueda ver qué funciona.

## ¿Cómo puede ayudar AEM Sites Optimizer?

[AEM Sites Optimizer](https://sitesoptimizer.live/) tiene dos oportunidades beta para las dos maneras en que los agentes personales usan tus páginas:
llamar a herramientas y leer el árbol de accesibilidad. Las páginas que ofrecen ambos son las únicas que cada agente puede utilizar de forma fiable,
por lo tanto, Sites Optimizer los trata como un solo trabajo.

### Integración de WebMCP (beta)

La oportunidad de integración de WebMCP recomienda herramientas de WebMCP para las páginas en las que es más probable que los agentes personales aterricen, grupos
en flujos y muestra qué páginas ya los han registrado. Puede previsualizar las herramientas recomendadas en su propio sitio
antes de implementarlos. Las herramientas están alojadas por usted: para publicarlas, agrega una etiqueta de script a cada página, generalmente
una vez en la plantilla de encabezado compartida. [Más información sobre la integración de WebMCP](https://sitesoptimizer.live/opportunities/webmcp-integration)

### Accesibilidad centrada en el agente (beta)

Muchos agentes personales dependen del árbol de accesibilidad para comprender una página. Las comprobaciones de oportunidades de accesibilidad centradas en el agente
si ese árbol es legible en sus páginas, para que un agente pueda nombrar, buscar y actuar en sus elementos. Arreglarlo ayuda
todos los agentes, incluidos los que no pueden llamar a las herramientas de WebMCP.
[Más información acerca de la accesibilidad centrada en el agente](https://sitesoptimizer.live/opportunities/agent-centric-accessibility)

Sites Optimizer también tiene una nueva pestaña, en versión beta para clientes de innovación conjunta, que muestra el tráfico de agentes personales a sus
sitio, para que pueda medir el resultado.

## Preguntas frecuentes

### ¿WebMCP ayuda a la visibilidad de SEO o Búsqueda por IA?

No directamente. Ni el explicador W3C ni la documentación de Chrome presentan WebMCP como una señal de clasificación o cita.
WebMCP ayuda a un agente personal a completar una tarea en una página a la que ya ha llegado. Encontrarse depende aún de la rastreabilidad,
contenido accesible y los fundamentos habituales de SEO.

### ¿Puede probar WebMCP sin afectar a los visitantes?

Sí. En Chrome, el indicador `chrome://flags/#enable-webmcp-testing` activa WebMCP solamente en su propio explorador, de modo que puede
pruebe una herramienta localmente primero. El equipo de Chrome también ofrece extensiones de prueba, como el Inspector de herramientas de contexto de modelo,
lo que le permite probar las herramientas de una página con un agente personal mediante mensajes en lenguaje sencillo. Los visitantes de Chrome solo obtienen WebMCP
después de registrar el sitio en la versión de prueba de origin y agregar su token a las páginas.

### ¿Cambia algo una herramienta WebMCP para los visitantes humanos?

No. El registro de una herramienta no cambia la página que ven los usuarios. En los exploradores que no son compatibles con WebMCP, un script de registro
que comprueba la API simplemente no hace nada. La interfaz humana sigue siendo la forma principal de utilizar el sitio, y las herramientas
trabaje junto a él para agentes personales.

### ¿Necesita un sitio de contenido WebMCP?

No necesariamente. La búsqueda de contenido es el lugar más fácil para comenzar y un índice estático de sus artículos puede ser suficiente.
Las mayores ganancias se obtienen en sitios con mucha acción, como comercio electrónico, reservas de viajes, paneles de software y complejos
formularios, donde una herramienta ahorra a un agente personal muchos pasos y evita errores costosos. Para cualquier sitio, la accesibilidad es lo primero.

## Documentación relacionada

* [WebMCP explainer, W3C Web Machine Learning Community Group](https://github.com/webmachinelearning/webmcp)
* [WebMCP, Chrome para desarrolladores](https://developer.chrome.com/docs/ai/webmcp)
* [Herramientas del sitio, ChatGPT Learn](https://learn.chatgpt.com/docs/webmcp)
* [Oportunidad de problemas de accesibilidad, AEM Sites Optimizer](https://experienceleague.adobe.com/es/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)

## Acerca del autor

**Quentin Yacoub**, especialista en SEO/GEO en Adobe

Quentin comenzó en SEO en 2021. Crea herramientas que optimizan el rendimiento orgánico en las búsquedas tradicionales con AEM
Sites Optimizer y descubrimiento impulsado por IA con Adobe Brand Visibility.

[Conectar en LinkedIn](https://www.linkedin.com/in/quentin-yacoub-seo-geo-specialist/)
