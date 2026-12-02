---
title: Auditoría de vínculos internos de comprobación preliminar
description: Obtenga información acerca de la auditoría Vínculos internos en Comprobación preliminar para AEM Sites Optimizer.
badgePreflightSEO: label="Comprobación preliminar - SEO" type="Caution" url="../seo.md" tooltip="Comprobación preliminar - SEO"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: baa8fd421a1e8c13fe6a3ee1f3c825cc330d8aae
workflow-type: tm+mt
source-wordcount: '1406'
ht-degree: 0%
---
# Comprobación preliminar - Auditoría de vínculos internos

La auditoría **Vínculos internos** revisa los vínculos de la página que apuntan a su propio sitio. La auditoría comprueba cada vínculo interno de la página que está editando e indica los que están rotos, no son seguros o apuntan a un lugar que un visitante no puede seguir.

## Por qué es importante

Un vínculo interno roto es un callejón sin salida para el lector y un rastree desperdiciado para un motor de búsqueda, que no pasa ningún valor a la página a la que estaba destinado. Los vínculos internos también son el tipo más fácil de romper por accidente: una página se mueve o se le cambia el nombre, y cada vínculo a ella deja de funcionar silenciosamente. Como todos los vínculos están en su propio sitio, también son los que puede corregir usted mismo.

## Lo que comprueba la auditoría

La auditoría informa de una oportunidad para cada vínculo interno que tiene uno de los siguientes problemas:

* **Vínculo roto:** el vínculo devuelve un error, como `Status 403` o `Status 404`, o sigue devolviendo `Status 500` o `Status 501` después de que la comprobación preliminar lo reintente. De la misma manera, se informa de un vínculo que llega al error después de una redirección.
* **Vínculo no seguro:** el vínculo usa `http://` en lugar de `https://`. Cuando funciona la versión segura de la misma dirección URL, Comprobación preliminar la ofrece como sugerencia.
* **URL del editor:** el vínculo apunta a una URL del editor de AEM en lugar de a la página de contenido. El vínculo funciona mientras crea, lo que hace que sea fácil pasarlo por alto, pero todos los visitantes aterrizan en la interfaz de creación. Las comprobaciones sugieren la dirección URL de contenido.
* **Falta el fragmento:** el vínculo apunta a un anclaje, como `#pricing`, que la página de destino no tiene. La página sigue abriéndose, pero el lector llega en la parte superior de la misma en lugar de la sección a la que se refería, por lo que es menos grave que un vínculo roto. Si la página tiene el mismo anclaje con mayúsculas de forma diferente, la comprobación preliminar sugiere el anclaje corregido. Si la página de destino en sí está rota, se mostrará como **vínculo roto**.
* **Vínculo no verificado:** la comprobación agotó el tiempo de espera o produjo un error de red, o el vínculo siguió devolviendo `Status 429` (demasiadas solicitudes) o un error de servidor distinto de `Status 500` o `Status 501`, como `Status 503`. La comprobación preliminar no puede comprobar si el vínculo funciona, por lo que le pide que lo compruebe usted mismo en lugar de informar de que está dañado.

Un vínculo que se resuelve correctamente no se marca, aunque tenga varias redirecciones en camino. Tampoco lo es un vínculo que redirija a un sitio diferente, ya que ya no es un vínculo interno.

## Qué vínculos se comprueban

Un vínculo es interno cuando su host es el host de la página que está editando. El host es el nombre de dominio más cualquier puerto no estándar. Los vínculos a cualquier otro host, incluido un subdominio del sitio, son externos. La auditoría [Vínculos externos](./external-links.md) los comprueba en su lugar.

Cuando edita una página en una instancia de autor, un vínculo con una dirección URL completa del sitio publicado, como `https://www.example.com/en/page.html`, tiene un host diferente. La auditoría de vínculos externos lo comprueba.

La auditoría omite dos tipos de vínculos:

* Vínculos de navegación del sitio, a menos que los incluya. Ver [Incluir vínculos de navegación del sitio](#include-site-navigation-links).
* Vínculos que coinciden con una entrada de **direcciones URL que se deben omitir**. Ver [Omitir direcciones URL específicas](#ignore-specific-urls).

## Comprobación de los vínculos

La auditoría comprueba los vínculos de la sesión de creación para que los vea como ha iniciado sesión para verlos. Una página que solo existe en la instancia de autor se resuelve correctamente en lugar de parecer rota. Dado que el sitio se está ejecutando y usted ha iniciado sesión, un error como `Status 403` o `Status 500` indica un problema con la página vinculada.

Los vínculos que el verificador de vínculos de AEM ya ha marcado como no válidos se incluyen en la auditoría, aunque el editor elimine el vínculo en el que se puede hacer clic de la página. A continuación, se vuelven a comprobar en lugar de asumir una confianza, por lo que no se informa de ningún vínculo que haya comenzado a funcionar.

Cuando una comprobación agota el tiempo de espera, produce un error de red o devuelve `Status 429` o un error de servidor, la comprobación preliminar reintenta el vínculo hasta dos veces más. No se informa de ningún vínculo que funcione en un reintento.

Se informa de una oportunidad por cada lugar donde aparece un vínculo, por lo que un vínculo incorrecto utilizado en tres puntos le ofrece tres instancias que corregir, cada una de las cuales resalta su propio punto en la página. Cuando uno de esos puntos tiene más de un problema, la comprobación preliminar los muestra juntos en una tarjeta.

## Incluir vínculos de navegación del sitio

De forma predeterminada, la auditoría Vínculos internos omite los vínculos de navegación del sitio. Estos vínculos no se comprueban ni se incluyen en el informe. Un vínculo en el cuerpo de la página sigue activado aunque la misma URL también aparezca en un menú.

Un vínculo se cuenta como navegación si el vínculo en sí o cualquier antecesor es un elemento `<nav>` o tiene un atributo `role="navigation"`.

Para incluir vínculos de navegación en la siguiente ejecución de auditoría:

1. Antes de iniciar una auditoría o después de que finalice una ejecución, abra **Opciones** (el icono de los controles deslizantes) en el encabezado de Comprobaciones. Si el icono de los controles deslizantes no está visible, abra **Más acciones** (**...**) y seleccione **Opciones**.
1. Select **Mostrar vínculos de navegación del sitio**.
1. Select **Analice la página** para iniciar una ejecución o **Vuelva a analizar** si ya se muestran los resultados.

![Menú de opciones de comprobación preliminar con la opción Mostrar vínculos de navegación del sitio](./assets/internal-links/options-menu.png){align="center"}

**Mostrar vínculos de navegación del sitio** controla qué vínculos comprueba la auditoría, no solo qué resultados muestra.

Cambiar la configuración no inicia una auditoría ni cambia los resultados que ya están en pantalla. Cuando esos resultados usan una configuración diferente, aparece un punto en **Reanalizar**, con la etiqueta **Reanalizar para aplicar la nueva configuración**. Vuelva a ejecutar las auditorías para aplicar el cambio o restaure la configuración anterior para borrar el punto.

La comprobación preliminar guarda la configuración en el explorador y la conserva después de cerrar la sesión. Las pestañas del mismo sitio comparten la configuración. Para volver a omitir los vínculos de navegación, borre **Mostrar vínculos de navegación del sitio** antes de la siguiente ejecución.

La configuración no está disponible mientras se estén ejecutando auditorías.

## Ignorar direcciones URL específicas

Algunos vínculos funcionan, pero la auditoría informa de ellos de todos modos. Por ejemplo, un vínculo con un fragmento que administra JavaScript, como una ruta en una aplicación de una sola página, se puede registrar como **Fragmento que falta**. Para dejar de informar sobre estos vínculos, agréguelos a **direcciones URL que se omitirán** en la [configuración de auditoría de comprobaciones](../../audit-settings.md#internal-links-urls-to-ignore). La auditoría no comprueba, cuenta ni informa de ningún vínculo que coincida con una entrada.

Puede establecer **direcciones URL para que se ignoren** en un sitio o en toda la organización si tiene permiso. En resumen:

* Introduzca la ruta a la que está vinculada la página. En un sitio de AEM, esa es la ruta de contenido, por ejemplo `/content/site/en/page.html`. En un sitio de Universal Editor con Edge Delivery Services, es la ruta de acceso del sitio, por ejemplo `/en/page`.
* La coincidencia es exacta y distingue entre mayúsculas y minúsculas. No se admiten caracteres comodín.
* Se omiten la cadena de consulta y la barra diagonal.
* Una entrada sin fragmento ignora todos los vínculos a esa página. Una entrada con un fragmento, como `/page#pricing`, ignora solamente los vínculos con exactamente ese fragmento.

La auditoría de vínculos internos comprueba solo los vínculos al host de la página que está editando. Para dejar de comprobar los vínculos a otro sitio, agregue su dominio a **Dominios que se omitirán** para la auditoría de [Vínculos externos](./external-links.md).

Para ver todas las reglas, vea [Vínculos internos: direcciones URL que se deben omitir](../../audit-settings.md#internal-links-urls-to-ignore). La configuración se aplica a la siguiente ejecución de comprobación preliminar.

Para abrir esta configuración en Comprobación preliminar, seleccione **Configuración de vínculos internos** (el icono del engranaje) al final del título de la auditoría en la página de detalles. Se abren en una nueva pestaña del explorador.

## Filtrado de los resultados

En la página de detalles, use el filtro que se encuentra junto al encabezado **Instancias** para mostrar solo algunas de las oportunidades:

| Filter | Oportunidades mostradas |
|---|---|
| **Todos** (predeterminado) | Cada oportunidad |
| **Roto** | Vínculos rotos y direcciones URL del editor |
| **Necesita verificación** | Vínculos no seguros, fragmentos que faltan y vínculos no verificados |

Un vínculo `http://` no seguro cuya versión `https://` está dañada tiene dos oportunidades en la misma tarjeta. **Roto** solo muestra la oportunidad de vínculo roto y **Necesita verificación** solo muestra la oportunidad de vínculo no seguro. Para obtener más información, consulte [Instancias de filtro](../../audit-results.md#filter-instances).

## Dónde se ejecuta la auditoría

La auditoría se ejecuta en el Editor de páginas de AEM Sites, en el Editor universal, en Adobe Managed Services (AMS) y en la creación basada en documentos a través de Sidekick.

## Cómo resolver

Cuando la auditoría encuentra oportunidades, cada una describe el problema y el cambio recomendado, e identifica el vínculo involucrado. Use **Resaltar en la página** para ir al vínculo del contenido y use la sección **URL actual** para copiar la URL o abrirla en una nueva pestaña y confirmar el problema. Para obtener información sobre cómo revisar y resolver oportunidades, consulte [Resultados de auditoría en comprobaciones](../../audit-results.md).
