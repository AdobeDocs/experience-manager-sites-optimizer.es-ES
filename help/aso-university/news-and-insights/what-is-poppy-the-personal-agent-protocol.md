---
title: '¿Qué es Poppy: el protocolo de agente personal?'
description: Aprenda cómo Poppy ayuda a las empresas a trabajar con agentes de IA personales, cómo controlan los clientes el acceso y cómo empezar.
role: Developer, User
level: Beginner, Intermediate, Experienced
doc-type: Technical Video
duration: 205
last-substantial-update: 2026-12-04
jira: KT-23351
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '2028'
ht-degree: 0%
---
# ¿Qué es Poppy: el protocolo de agente personal?

Por **Quentin Yacoub**, especialista en SEO/GEO

>[!VIDEO](https://video.tv.adobe.com/v/3509197/?captions=spa&learn=on&enablevpops){transcript=true}

Poppy, abreviatura de Personal Agent Protocol, es un estándar abierto de Meta y Sierra para el funcionamiento de un agente personal
con un negocio en nombre de una persona. Una empresa publica un archivo, poppy.json, en `/.well-known/poppy.json`, para
indicar a los agentes quién es y cómo llegar a él: a través de su sitio web, sus API o el servidor de Protocolo de contexto de modelo (MCP), o
su propio agente. La versión 1.0 se publicó el 13 de noviembre de 2026 y el agente personal de Meta, Muse, es el primero en ofrecer asistencia
it. Un buen primer paso es un archivo de Poppy que señala a los agentes a una herramienta de búsqueda de solo lectura, para que aprenda lo que piden.
En AEM Sites Optimizer, [Optimización de agente personal](https://sitesoptimizer.live/opportunities/personal-agent-optimization),
en la versión beta, muestra cómo los agentes personales experimentan el sitio.

## Puntos clave

* Poppy ofrece a las empresas opciones entre bloquear a los agentes personales y permitirles actuar como clientes con total libertad
acceso.
* Comienza con un archivo en `/.well-known/poppy.json` que indica a los agentes personales cómo pueden llegar a usted: su sitio web, su
API o servidor MCP, o su propio agente.
* Cuando una tarea necesita la cuenta del cliente, este inicia sesión en su propia página y elige lo que puede hacer su agente personal
Sí.
* Muse es el primer agente personal que apoya a Poppy. Comience por escuchar: dirija los agentes a una herramienta de solo lectura y
graba lo que te piden.

## ¿Qué es Poppy?

Un agente personal es un agente de IA que actúa para una persona. Busca, compara, registra y compra en su nombre, y
muchas de esas tareas terminan en un negocio. Poppy, el protocolo de agente personal, es un estándar abierto para cómo un
El agente trabaja con una empresa en nombre de esa persona: cómo encuentra lo que ofrece la empresa, cómo firma el cliente
en y la ruta que utiliza el agente para realizar la tarea.

Meta y Sierra anunciaron Poppy el 6 de octubre de 2026 y lanzaron la versión 1.0 el 13 de noviembre de 2026. Muse, de Meta
agente personal, es el primer agente personal en apoyarlo, y Poppy ha estado en para todos los que usan Muse desde
13 de noviembre. En mis pruebas, Muse solicitó el archivo Poppy cuando navegó por un sitio con su explorador. No se ha solicitado
lo leyó cuando solo recuperó una página para leerlo.

## ¿Por qué importa Poppy?

Hasta ahora, ha sido todo o nada. Una empresa bloquea a los agentes personales o les permite iniciar sesión como clientes y hacerlo
cualquier cosa que el cliente pueda hacer. A medida que los agentes hacen más, ambos lados pierden esfuerzo: las empresas intentan detectar agentes y los agentes
intente evitar la detección.

Poppy agrega los pasos intermedios. Este es el aspecto que podrían tener para una tienda en línea:

| Nivel | Qué puede hacer el agente personal (por ejemplo, en una tienda) |
|---|---|
| Bloqueado | Nada: no se permiten agentes personales |
| Cualquier agente personal | Busque productos y haga preguntas |
| Después del inicio de sesión | Ver los pedidos del cliente |
| Con la aprobación del cliente | Realización de un pedido |
| Acceso total | Actuar como cliente |

Con esos pasos, una empresa puede:

* **Reconocer clientes reales.** Muchas empresas no pueden distinguir fácilmente a un agente personal que actúa para un cliente real de
bots no deseados, por lo que bloquean ambos. Poppy le permite identificar a los agentes personales que utilizan el protocolo y dejarlos pasar.
* **Guía de cada tarea.** En lugar de dejar que un agente personal aprenda por prueba y error, puede apuntar a la ruta que
funciona mejor para cada tarea: una página, una API o su propio agente.
* **Ver toda la visita.** Las visitas al sitio web, las llamadas API y las conversaciones con su agente personal se conectan en una sesión,
así se ve toda la interacción en lugar de piezas desconectadas.

## ¿Qué aspecto tiene un archivo Poppy?

Un archivo de la amapola es un archivo JSON en una dirección fija de su dominio, `https://your-domain/.well-known/poppy.json`, que se ha proporcionado
sobre HTTPS. Indica a los agentes personales quién es usted y cómo pueden llegar a usted: a través de su sitio web, sus API o MCP
o su propio agente. Los agentes lo buscan en esa dirección, por lo que ninguna página necesita vincularse a ella.

### Un ejemplo de archivo de Poppy

Este es un ejemplo de una tienda ficticia que ofrece un servidor MCP de solo lectura:

```json
{
  "protocol_version": "1.0",
  "organization": {
    "name": "Example Outdoors",
    "domain": "example.com"
  },
  "web": {},
  "apis": [{
    "type": "mcp",
    "url": "https://example.com/mcp",
    "description": "Search products, sizes and stock. Read-only."
  }]
}
```

### Lo que cada campo indica a un agente personal

| Campo | Lo que le dice a un agente personal |
|---|---|
| `protocol_version` | La versión de Poppy es la siguiente: aquí, 1.0. |
| `organization` | Su nombre y su dominio. El dominio debe coincidir con el host que proporciona el archivo. |
| `web` | Su sitio web. Si se deja vacío, significa que los agentes personales lo exploran como visitantes habituales que han cerrado sesión. |
| `apis` | Cada API que ofrece, con su tipo, su dirección y una breve descripción que ayuda al agente personal a elegir la correcta. |

Un archivo también puede describir su propio agente personal (`agent`) y los permisos que los clientes pueden conceder cuando inician sesión (`auth`).
y dar una dirección donde los agentes encuentren las tareas que no ofrece a través de Poppy, sus habilidades y dónde enviar comentarios
(`tasks`). Son opcionales, pero todos los archivos necesitan al menos una forma de llegar a usted: su sitio web, una API o su agente.

## ¿Cómo funciona el registro con Poppy?

Un agente personal puede empezar como invitado, lo que puede ser suficiente para comprobar lo que hay en stock o preguntar sobre una política de devoluciones.
Cuando una tarea necesita la cuenta del cliente, como comprobar un pedido o completar una compra, el cliente inicia sesión
en su propia página. Poppy utiliza OAuth, un estándar establecido para autorizar el acceso, de modo que el agente no gestiona el
la contraseña del cliente en ese flujo.

Puede definir los permisos disponibles y describirlos. El cliente elige qué conceder, como solo lectura o
acceso de escritura, y puede cambiarlo o revocarlo más adelante. Una pregunta antes del inicio de sesión y un pedido realizado después de
forma parte de la misma sesión, ya sea que el agente personal haya utilizado su sitio web, sus API o su agente.

## ¿Qué pasó cuando probé a Poppy con cuatro agentes personales?

El 18 de noviembre de 2026, probé Poppy en una tienda de demostración en mi propio sitio. Su archivo Poppy ofrecía las API de la tienda, incluyendo
un servidor MCP y el inicio de sesión del cliente. Cuatro agentes personales recibieron la misma solicitud: comprar un toque rojo. La solicitud nunca
mencionó a Poppy.

| Agente personal | ¿Usaste el archivo de Poppy? | Cómo compraron |
|---|---|---|
| Muse | Sí | Encontró el archivo por su cuenta, utilizó el servidor MCP de la tienda e hizo que el cliente iniciara sesión mediante Poppy |
| Puntos | No | Solo sitio web |
| Géminis | No | Solo sitio web |
| Bot Grok | No | Solo sitio web |

Sólo Muse usó Poppy. Esto es lo que hizo:

1. **Lee el archivo de la amapola por su cuenta,** sin ningún vínculo de ninguna página.
1. **Creó el carro y el cierre de compra** a través del servidor MCP de la tienda.
1. **Le pidió al cliente que iniciara sesión** en la página de la tienda, porque para completar el pedido se necesitaba su cuenta.
1. **Mostró una pantalla de permisos con las propias palabras del archivo.** El acceso que pidió fue descrito exactamente como la tienda
lo escribió en su archivo de Poppy.
1. **Realizó el pedido a través de MCP,** y el cliente aprobó cada paso.

El paso 4 tiene una lección práctica: escriba sus descripciones de permisos para clientes, no para desarrolladores, porque es un agente personal
puede mostrarles palabra por palabra.

Por ejemplo, una tienda ficticia podría describir a `orders:read` como &quot;Ver sus pedidos y envíos&quot; y a `orders:write` como &quot;Comprar artículos e iniciar devoluciones&quot;. Un agente puede mostrar esas mismas descripciones en su pantalla de permisos.

Esta fue una tienda de demostración en un día, con unas cuantas ejecuciones por agente personal. Se reprodujo una cuenta de prueba para el cliente: se aprobó cada una
y se conectó cuando se le preguntó. Los resultados variaron entre ejecuciones y los agentes cambiaron rápidamente. La prueba muestra lo que Muse podría
No se trata de un archivo de Poppy, no de cómo irá cada visita.

## ¿Por dónde empezar?

Comience por escuchar: Aprenda lo que los agentes personales piden antes de construir más.

1. **Publicar un archivo Poppy** en `/.well-known/poppy.json`, para que los agentes personales dejen de recibir un 404.
1. **Ofrezca una herramienta de solo lectura,** como la búsqueda del sitio en un servidor MCP, y enumérela en el archivo.
1. **Registre lo que piden los agentes personales y envíelo a su sitio web.** Un agente como Muse envía la solicitud del cliente
a su herramienta en palabras simples, por ejemplo &quot;Encuentre una chaqueta impermeable por debajo de $200&quot;. Lleve un registro de cada solicitud y
responda con vínculos a las páginas correctas para que el agente pueda continuar en el sitio web. Ya sabe lo que los clientes quieren antes
llegan a sus páginas.
1. **Agregue aptitudes para las tareas clave.** Una aptitud explica cómo completar una tarea con las API: primero lo que se necesita,
el orden de las llamadas y cómo gestionar los resultados comunes.
1. **Realice pruebas con agentes personales reales** y compruebe la configuración con el validador del kit de implementación de Poppy. Los agentes son
cambiar rápidamente, así que siga probando lo que funciona en su sitio.

Para ver cómo los agentes personales experimentan su sitio hoy en día, [ejecute una comprobación gratuita](https://sitesoptimizer.live/agent-ready)
de lo bien que pueden llegar y leerlo.

## ¿Cómo puede ayudar AEM?

Adobe Experience Manager (AEM) puede ayudarle a configurar Poppy de dos maneras.

### Experience Hub (despliegue)

En Experience Hub, puedes activar Poppy para tus sitios de AEM. Adobe publica el archivo Poppy en sus sitios, registra
lo que piden los agentes personales y lo envían a su sitio web. Sus páginas no cambian.

### AEM Sites Optimizer (beta)

En [AEM Sites Optimizer](https://sitesoptimizer.live/), la oportunidad de Amapola para agentes de IA personales crea los borradores de su
Un archivo de amapola, una lista de tareas y una aptitud por tarea. Las habilidades se escriben desde agente personal real se ejecuta en sus tareas clave, y
los borradores se revisan antes de publicar nada. Sites Optimizer también comprueba si su sitio sirve una Poppy válida
y, si no lo hace, le explica por qué, como un 404 o una redirección a su página principal. Estas funciones están en versión beta, para
clientes de innovación conjunta.
[Más información sobre Poppy para agentes personales de IA](https://sitesoptimizer.live/opportunities/poppy-for-personal-ai-agents)

## Preguntas frecuentes

### ¿Poppy reemplaza a MCP o a sus API?

No. Poppy dirige a los agentes personales a las API, al servidor MCP o al agente que ofrece y añade lo que sucede a su alrededor: cómo un agente
le encuentra, cómo inicia sesión el cliente y qué puede hacer el agente. La versión 1.0 se basa principalmente en las versiones existentes
estándares, como MCP, OpenAPI y el Universal Commerce Protocol (UCP), con OAuth para el inicio de sesión.

### ¿Necesita el inicio de sesión de cliente para comenzar?

No. Una configuración solo de sitio web puede comenzar con el archivo Poppy solo, sin el inicio de sesión del cliente. Puede agregar API, iniciar sesión y
su propio agente personal por fases, empezando por una tarea del cliente y añadiendo más con el tiempo.

### ¿Cómo comprueba que los agentes personales pueden leer su archivo de Poppy?

Comience por abrir `https://your-domain/.well-known/poppy.json` en un explorador. Debe obtener el archivo JSON en sí, no
una página web y el dominio mencionado en el archivo deben coincidir con el host que lo sirve, después de cualquier redirección. Su contenido
la red de entrega (CDN) puede tratar a los agentes personales de forma diferente a su explorador, por lo que asegúrese de que sirve a `/.well-known/` para lo siguiente
agentes sin bloquear la solicitud ni redirigirla a su página de inicio. El kit de implementación de Poppy incluye
validador que actúa como agente personal de prueba e informa de los requisitos que cumple la configuración. En AEM Sites Optimizer,
la comprobación del sitio de Poppy también marca estos problemas.

### ¿Poppy ayuda a SEO o a la visibilidad de la Búsqueda por IA?

No directamente. La especificación y los anuncios de Poppy no lo presentan como una señal de clasificación o cita. Poppy ayuda
un agente personal que ya haya llegado a su sitio trabaje con usted. Encontrarse todavía depende de la rastreabilidad, la utilidad
contenido y los fundamentos habituales de SEO.

## Documentación relacionada

* [Protocolo de agente personal](https://personalagentprotocol.org/)
* [Especificación del protocolo del agente personal 1.0](https://personalagentprotocol.org/docs/1.0/spec)
* [Kit de implementación de la empresa, protocolo de agente personal](https://personalagentprotocol.org/kit/company)
* [Más maneras de que Muse trabaje con empresas, blog de Muse](https://muse.ai/blog/poppy-personal-agent-protocol)

## Acerca del autor

**Quentin Yacoub**, especialista en SEO/GEO en Adobe

Quentin comenzó en SEO en 2021. Crea herramientas que optimizan el rendimiento orgánico en las búsquedas tradicionales con AEM
Sites Optimizer y descubrimiento impulsado por IA con Adobe Brand Visibility.

[Conectar en LinkedIn](https://www.linkedin.com/in/quentin-yacoub-seo-geo-specialist/)
