---
title: Configuración de auditoría de comprobaciones
description: Obtenga información sobre cómo configurar las auditorías de comprobaciones para un sitio o para toda la organización en AEM Sites Optimizer.
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: baa8fd421a1e8c13fe6a3ee1f3c825cc330d8aae
workflow-type: tm+mt
source-wordcount: '2010'
ht-degree: 0%
---
# Configuración de auditoría de comprobaciones

![La página Configuración de comprobaciones con la auditoría de vínculos internos expandida, muestra las direcciones URL que se deben omitir para el sitio y para la organización](./assets/audit-settings/hero.png){align="center"}

Algunas auditorías de comprobaciones tienen configuraciones que cambian lo que comprueban, como vínculos que se deben ignorar. Estas configuraciones se administran en AEM Sites Optimizer, en la página **Configuración de comprobaciones**. Puede configurar cada uno para un solo sitio o para toda la organización si tiene permiso. Ver [Quién puede cambiar la configuración](#who-can-change-the-settings).

Las siguientes auditorías tienen configuraciones:

| Auditoría | Configuración | Qué hace |
|---|---|---|
| [Vínculos externos](./opportunities/seo/external-links.md) | **Dominios para omitir** | Los vínculos a estos dominios y sus subdominios no se comprueban ni registran. |
| [Vínculos internos](./opportunities/seo/internal-links.md) | **URL que se deben ignorar** | Los vínculos que coinciden con estas entradas no se comprueban, contabilizan ni registran. |

## Abra la configuración de Comprobaciones

1. Ir a [AEM Sites Optimizer](https://experience.adobe.com/sites-optimizer/home).
1. Select **Settings** (el icono del engranaje) en el panel de navegación izquierdo.
1. En la tarjeta **Configuración de comprobaciones**, seleccione **Administrar configuración**.

Se abre la página **Configuración de comprobaciones** para el sitio seleccionado en Sites Optimizer. El texto debajo del título de página incluye el dominio del sitio, para que pueda ver qué sitio está cambiando.

La página enumera todas las auditorías que tienen configuraciones y se ejecutan para este sitio. Si una auditoría no se ejecuta para el sitio, no se muestra su configuración. Expanda una auditoría para ver y cambiar su configuración.

Si no se ejecuta ninguna auditoría con la configuración para el sitio, la página muestra **No hay configuración de comprobaciones para este sitio**. Para activar una auditoría, póngase en contacto con Asistencia al cliente de Adobe.

### Abra la configuración en Comprobación preliminar

* **Todas las auditorías:** seleccione **Configuración** (el icono del engranaje) en el encabezado de Comprobaciones o en **Más acciones** (**...**).
* **Una auditoría:** en la página de detalles de **Vínculos internos** o **Vínculos externos**, seleccione **Configuración de vínculos internos** o **Configuración de vínculos externos** (el icono del engranaje) al final del título de la auditoría. La página se abre con esta auditoría expandida.

La página se abre en una nueva pestaña del explorador, correspondiente al sitio de la página que está editando. Si pertenece a más de una organización, se abrirá en la organización que utilizó por última vez en Experience Cloud. Si el sitio está en otra organización, cambie a esa organización y vuelva a abrir la configuración.

### Vínculo a la configuración de comprobación preliminar

Para vincular directamente a la página **Configuración de comprobaciones** de un sitio, usa la siguiente URL. Reemplace `<org>` por su organización y `<site id>` por el ID del sitio:

```
https://experience.adobe.com/#/@<org>/sites-optimizer/sites/<site id>/settings/preflight
```

Para abrir la página con una auditoría ya expandida, agregue el parámetro `audit` con el nombre de la auditoría de la tabla siguiente. Por ejemplo:

```
https://experience.adobe.com/#/@<org>/sites-optimizer/sites/<site id>/settings/preflight?audit=internal-links-preflight
```

| Auditoría | Valor de `audit` |
|---|---|
| Vínculos externos | `external-links-preflight` |
| Vínculos internos | `internal-links-preflight` |

Sin el parámetro `audit`, la página se abre con todas las auditorías contraídas. Lo mismo ocurre cuando el valor no está en la tabla o cuando la auditoría no se ejecuta para el sitio. En estos casos, la página también elimina el parámetro de la dirección URL.

## Quién puede cambiar la configuración

Cualquier persona que pueda ver un sitio puede abrir su página **Configuración de comprobaciones**. Para cambiar la configuración, necesita el siguiente acceso. Para obtener más información, consulte [Administrar permisos de usuario](../manage-permissions.md).

* **Este sitio:** la capacidad **Configure** para el sitio. Sin ella, la página muestra **Puede ver esta configuración, pero no tiene permiso para cambiarla.** Si [administración de usuarios y acceso](../manage-permissions.md#turn-on-user-and-access-management) no está activada para su organización, cualquier persona que pueda abrir la página podrá cambiar la configuración de este sitio.
* **Organización:** la capacidad **Configurar** para el sitio y el acceso en toda la organización que incluye **Configurar**. Consulte [Funciones en toda la organización](../manage-permissions.md#organization-wide-roles-admin-console).

Cuando puede cambiar la configuración de este sitio pero no la de la organización, puede ver las entradas de la organización, pero no puede cambiarlas. La página muestra una de las siguientes notas para explicar por qué:

| Nota | Qué hacer |
|---|---|
| **Puede cambiar la configuración de este sitio, pero no de la organización. Para obtener acceso, pregunte a un administrador de su organización.** | Solicite a un administrador de su organización acceso en toda la organización. |
| **Puede cambiar la configuración de este sitio, pero no de la organización. Para cambiar la configuración de la organización, póngase en contacto con el servicio de atención al cliente de Adobe.** | La administración de usuarios y acceso no está activada para su organización, por lo que solo Adobe puede cambiar la configuración de la organización. Póngase en contacto con Asistencia al cliente de Adobe. Ver [Activar la administración de usuarios y acceso](../manage-permissions.md#turn-on-user-and-access-management). |
| **No pudimos comprobar si puede cambiar la configuración de la organización. Inténtelo de nuevo más tarde.** | Sites Optimizer no pudo comprobar su acceso. Vuelva a cargar la página más tarde. |

## Configuración del sitio y de la organización

Cada configuración tiene dos listas de entradas:

* **Este sitio:** entradas que se aplican solamente al sitio que está cambiando.
* **Organización:** entradas que se aplican a todos los sitios de su organización.

La auditoría utiliza ambas listas juntas. Por ejemplo, si la lista de organización omite `example.com` y la lista de este sitio ignora `example.org`, la auditoría de vínculos externos de este sitio ignora ambos dominios.

La página muestra las entradas de ambas listas en una tabla. La columna **Ámbito** muestra la lista en la que se encuentra cada entrada:

| Ámbito | La entrada se encuentra en | Se aplica a | **Se aplica a** en el cuadro de diálogo |
|---|---|---|---|
| **Sitio** | La lista de este sitio | Solo este sitio | **Este sitio** |
| **Organización** | La lista de organizaciones | Todos los sitios de su organización | **Organización** |
| **Org** y **Site** | Ambas listas | Todos los sitios de su organización | **Organización** |

La siguiente columna, con el nombre de la configuración, como **URL que se deben ignorar**, muestra la entrada. Si puede cambiar la entrada, su fila también tiene los botones editar y quitar.

* Una entrada para este sitio no puede repetir una entrada de organización porque la entrada de organización ya se aplica a este sitio. La página muestra **Esta entrada ya se aplica a la organización.**
* Cuando se agrega una entrada de organización que la lista de este sitio ya tiene, la página quita la entrada de la lista de este sitio y se lo indica. Las listas de otros sitios no cambian.
* Una entrada puede estar en ambas listas si se ha guardado en ambas antes. Cuando cambie la configuración de la organización y edite esta entrada, el cuadro de diálogo se iniciará en **Organización** y el cambio reemplazará a ambas copias.

## Agregar, cambiar y quitar entradas

Para agregar una entrada:

1. Expanda la auditoría.
1. Seleccione **Añadir**. Se abre un cuadro de diálogo.
1. Introduzca la entrada.
1. Si puede cambiar la configuración de la organización, elija **Se aplica a**: **Este sitio** (predeterminado) o **Organización**. De lo contrario, la entrada se aplica a este sitio.
1. Seleccione **Añadir**. Si la entrada no es válida, el cuadro de diálogo le dirá por qué y no se agregará nada.

Una nueva entrada muestra **Nuevo** en la parte superior de la tabla hasta que guarde.

Para cambiar una entrada existente, utilice los botones de su fila:

* Para cambiar la entrada, seleccione el botón de edición (el icono de lápiz). Cambie la entrada y seleccione **Aplicar**. Si puede cambiar la configuración de la organización, también puede cambiar **Se aplica a** para mover la entrada a la otra lista.
* Para eliminar la entrada, seleccione el botón Eliminar (el icono de la papelera).

Sólo puede cambiar y eliminar entradas de organización si puede cambiar la configuración de la organización.

Los cambios no se guardarán hasta que seleccione **Guardar**. Hasta entonces, el título de la auditoría muestra **Cambios sin guardar**. Para deshacer todos los cambios no guardados de la auditoría, seleccione **Descartar cambios**.

## Guardar la configuración

Select **Guardar** para guardar los cambios para una auditoría. Cada auditoría tiene su propio botón **Guardar**.

Si los cambios incluyen entradas de la organización, **guarde los cambios para la organización?** Este cuadro de diálogo le pide que confirme, ya que los cambios se aplican a todos los sitios de su organización. Select **Guardar** para continuar.

Cuando se complete la operación de guardar, la página mostrará **Configuración de comprobaciones guardada.**

Si otro usuario ha cambiado la configuración de la organización mientras estaba editando, el guardado se detiene y la página vuelve a cargar la configuración. Vuelva a realizar los cambios y, a continuación, guarde.

La configuración se aplica a la siguiente ejecución de comprobación preliminar. No cambian los resultados que ya muestra la comprobación preliminar. Para aplicar la nueva configuración a una página, seleccione **Volver a analizar** en Comprobación preliminar. Ver [resultados de auditoría en comprobación preliminar](./audit-results.md#toolbar).

## Vínculos externos: Dominios que se deben ignorar

Los vínculos a un dominio de **Dominios que se van a omitir** y a sus subdominios no se comprueban y no se informa de ellos. Por ejemplo, `example.com` también ignora `www.example.com` y `blog.example.com`. Sin embargo, `www.example.com` no omite `example.com`.

Introduzca solo un nombre de dominio:

* No incluya `https://`, una ruta de acceso, un puerto, espacios ni caracteres comodín como `*`.
* Incluya al menos un punto, como `example.com`.
* Utilice solo letras, números, guiones y puntos. Un guión no puede ser el primero o el último entre dos puntos.
* Escriba un nombre de dominio internacionalizado en su formulario `xn--` (punycode). Por ejemplo, escriba `bücher.example` como `xn--bcher-kva.example`.

Las letras mayúsculas pasan a ser minúsculas y se elimina un punto al final. Cada lista puede tener hasta 200 dominios.

Para obtener más información sobre la auditoría, consulte [Auditoría de vínculos externos](./opportunities/seo/external-links.md).

## Vínculos internos: URL que se deben ignorar

La auditoría de vínculos internos no comprueba, cuenta ni informa de ningún vínculo que coincida con una entrada de **direcciones URL que se deban omitir**.

### Introduzca una entrada

Introduzca la ruta a la que está vinculada la página:

* En un sitio de AEM, escriba la ruta de acceso de contenido, por ejemplo `/content/site/en/page.html`.
* En un sitio que use el Editor universal con Edge Delivery Services, escriba la ruta del sitio, por ejemplo `/en/page`.

Se eliminan los espacios antes y después de una entrada. Cada lista puede tener hasta 200 entradas. Cada entrada puede tener hasta 2048 caracteres, contando la ruta de acceso, `#` y el fragmento.

### Cómo coinciden los vínculos

* **Exacto y que distingue entre mayúsculas y minúsculas:** una entrada coincide únicamente con la misma ruta de acceso. No se admiten caracteres comodín.
* **Se omiten tanto la cadena de consulta como la barra diagonal:**. `/a` y `/a/` son la misma entrada, pero `/a.html` es una entrada diferente.
* **Página de inicio:** `/` ignora solamente los vínculos a la página de inicio, no a todo el sitio.
* **Fragmentos:** una entrada sin fragmento ignora todos los vínculos a esa página. Una entrada con un fragmento, como `/page#pricing`, ignora solamente los vínculos con exactamente ese fragmento.
Agregue el fragmento cuando JavaScript lo administre, por ejemplo una ruta como `/app#/settings` o una pestaña que se genere cuando se cargue la página. A continuación, la comprobación **Falta fragmento** no informa de ningún vínculo que funcione.
* **Los caracteres codificados:** un carácter codificado y el carácter sin formato son iguales. Por ejemplo, `/fr/%C3%A9t%C3%A9.html` y `/fr/été.html` coinciden. Un `%`, `/`, `?`, `#` o espacio codificado, como `%20`, permanece codificado. Un `%` que no inicia un carácter codificado se guarda como `%25`.
* **Segmentos de puntos:** `.` y `..` segmentos resueltos. Por ejemplo, `/a/../b` se guardó como `/b`.
* **Host:** una entrada con un host, como `https://www.example.com/a`, sólo coincide con los vínculos a ese host y puerto. `http` y `https` son iguales.
La auditoría de vínculos internos comprueba solo los vínculos al host de la página que está editando. Por lo tanto, una entrada con otro host no suele tener ningún efecto. Para omitir los vínculos a otro sitio, agregue su dominio a [Dominios para omitir](#external-links-domains-to-ignore).

### Entradas que no son válidas

La página no agrega una entrada y Sites Optimizer no la guarda cuando la entrada:

* no tiene host y no comienza con `/`. Por ejemplo, `page.html`, `../page.html`, `?x` y `..` no son válidos. No se guardan como página principal.
* comienza con `//`.
* contiene un espacio o un carácter de control en el host, la ruta o el fragmento. Se permite un espacio en la cadena de consulta, porque se omite la cadena de consulta.
* contiene una tabulación o un salto de línea.
* contiene `*`, también cuando está codificado como `%2A`.
* contiene un nombre de usuario o una contraseña, como `user:password@`.
* utiliza un esquema distinto de `http` o `https`.
* tiene una dirección IPv6 entre corchetes como host.
* tiene un host internacionalizado que no está en punycode.

### Avisos cuando se añade una entrada

Después de agregar una entrada, la página puede mostrar un aviso en su fila. Un aviso le indicará cuándo:

* la página cambió la entrada al formulario en el que se guardó, por ejemplo, sin una cadena de consulta o una barra diagonal.
* la entrada tiene un host, por lo que solo coincide con los vínculos a ese host. Ver **Host** en [Cómo coinciden los vínculos](#how-links-are-matched).
* la entrada también cubre las entradas que ya están en la lista. Por ejemplo, usted agregó `/my/page` mientras `/my/page#hello` se encuentra en la lista. La página mantiene `/my/page#hello`, pero ya no tiene ningún efecto. Quítelo si ya no lo necesita.

La página no agrega ninguna entrada que ya cubra una entrada más amplia. Por ejemplo, `/a` ya omite `/a#top` y `https://www.example.com/a`, por lo que no puede agregarlos. Para ignorar solo los vínculos más estrechos, elimine primero la entrada más amplia.

Para obtener más información sobre la auditoría, consulte [Auditoría de vínculos internos](./opportunities/seo/internal-links.md).
