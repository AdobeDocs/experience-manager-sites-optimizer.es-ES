---
title: Integración de Sites Optimizer con Jira
description: Aprenda a preparar Jira Cloud, conectarlo a AEM Sites Optimizer y crear tickets de Jira a partir de problemas de oportunidad, con y sin archivos adjuntos de parches de código.
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 02af6a1c4620fb1db77dbbb233ec9f7a1c8d5d9d
workflow-type: tm+mt
source-wordcount: '2746'
ht-degree: 3%
---

# Integración de Sites Optimizer con Jira

Convierta los problemas de oportunidad en tickets de Jira sin salir de AEM Sites Optimizer. Cada ticket lleva las páginas afectadas, los detalles del problema y la corrección sugerida, para que su equipo pueda planificar y rastrear el trabajo en Jira. Cuando se sugiere un parche de código para los problemas seleccionados, Sites Optimizer lo adjunta al ticket.

<!-- VIDEO TODO: end-to-end overview (connect, configure, create). Upload through Experience League, then replace this comment with the video shortcode using the hosted video ID. -->

>[!NOTE]
>
>La integración solo funciona con **sitios de Jira Cloud**. El centro de datos de Jira y el servidor Jira no son compatibles.

<!-- CONFIRM: availability wording. Trial users get the integration by default. Confirm what to tell paid customers (enablement through the account team / CSE?). The Create Jira ticket dialog shows a Beta badge, so confirm whether to say Beta or Early Access. -->

>[!AVAILABILITY]
>
>Póngase en contacto con el equipo de su cuenta o con el ingeniero de éxito del cliente si no ve **Conectarse a Jira Cloud** en **Configuración** o **Crear ticket** en oportunidades compatibles.

## Funcionamiento {#how-it-works}

La configuración de la integración consta de tres fases:

| Escenario | Quién lo hace | Dónde |
|---|---|---|
| [Prepare sus cuentas](#prerequisites) | Administrador del sitio Jira y administrador de la organización Adobe | Atlassian Administration y Adobe Admin Console |
| [Conectar Jira y establecer valores predeterminados](#configure-jira) | Usuario de Sites Optimizer que autoriza la conexión | **Configuración** en Sites Optimizer |
| [Crear tickets](#create-tickets) | Cualquiera que trabaje en oportunidades | Páginas de oportunidad |

Una vez haya completado las dos primeras etapas para su organización. Después, cualquier persona con acceso a puede crear tickets a partir de las oportunidades de admitidas.

## Prepare sus cuentas {#prerequisites}

Sites Optimizer crea tickets de Jira en nombre de la cuenta que autoriza la conexión. Prepare esa cuenta tanto en Jira como en Adobe antes de conectarse. Estos pasos se aplican a todos los sitios de Jira Cloud.

>[!TIP]
>
>Use una cuenta de servicio dedicada para la conexión, por ejemplo `aso-jira@yourcompany.com`, en lugar de una cuenta personal. Una cuenta personal funciona, pero no es recomendable: los tickets se crean en nombre de esa persona y la conexión depende de su acceso.

### Invite la cuenta a su sitio de Jira {#invite-to-jira}

1. Vaya a [admin.atlassian.com](https://admin.atlassian.com), seleccione su organización y seleccione **Invitar usuarios**.

   ![Página de información general sobre la administración de Atlassian con la acción rápida Invitar usuarios](./assets/jira-integration/atlassian-invite-users.png){align="center"}

1. Introduzca la dirección de correo electrónico de la cuenta.
1. En la lista **Aplicaciones**, encuentra **Jira** y establece **Rol** en **Usuario**. No use **Invitado**, que solo proporciona acceso a un espacio asignado.

   ![Invitar al diálogo de usuarios con el rol Jira establecido en Usuario](./assets/jira-integration/atlassian-invite-role-user.png){align="center"}

1. Establezca **Pertenencia al grupo** en `jira-users-<site>`, el grupo Jira predeterminado. Esto otorga acceso al producto y al rol de proyecto **Miembro** integrado.

   ![Lista de miembros del grupo con el grupo jira-users predeterminado resaltado](./assets/jira-integration/atlassian-invite-group-membership.png){align="center"}

1. Confirme que la función es **Usuario** y que el grupo es `jira-users-<site>` y, a continuación, seleccione **Enviar invitación**.

La cuenta invitada acepta la invitación y inicia sesión con una cuenta Atlassian o la crea.

>[!IMPORTANT]
>
>La cuenta debe poder crear problemas en cada proyecto Jira en el que quiera que Sites Optimizer cree tickets. Si sus proyectos utilizan esquemas de permisos personalizados, pídale al administrador de Jira que conceda a la cuenta el permiso **Crear problemas**.

### Conceder acceso a la cuenta a Sites Optimizer {#grant-aso-access}

La cuenta que autoriza la conexión Jira debe poder iniciar sesión en Sites Optimizer para su organización. La forma de conceder ese acceso depende de su plan de Sites Optimizer.

>[!BEGINTABS]

>[!TAB Clientes de pago]

Añada la cuenta a un perfil de producto de AEM Sites Optimizer en Adobe Admin Console:

1. Vaya a [adminconsole.adobe.com](https://adminconsole.adobe.com) y seleccione **Productos** > **Adobe Experience Manager Sites Optimizer**.
1. Seleccione el perfil de producto que necesita la cuenta. La integración de Jira está disponible en todos los perfiles de producto de Sites Optimizer.

   ![Adobe Admin Console muestra los perfiles de producto de Sites Optimizer](./assets/jira-integration/admin-console-product-profiles.png){align="center"}

1. Seleccione la ficha **Usuarios**, seleccione **Agregar usuario**, escriba la dirección de correo electrónico de la cuenta y seleccione **Guardar**.

Para obtener más información acerca de los perfiles y funciones de productos, consulte [Administrar permisos de usuario](/help/documentation/manage-permissions.md).

>[!TAB Clientes de prueba]

La versión de prueba de Sites Optimizer no incluye perfiles de producto de Sites Optimizer en Admin Console. En su lugar, la cuenta necesita acceder a Adobe Experience Manager en su organización de Adobe:

1. Asegúrese de que la cuenta sea un usuario de su organización de Adobe.
1. Asegúrese de que se asigne a la cuenta un perfil de producto para al menos uno de estos productos:

   * **Adobe Experience Manager as a Cloud Service**
   * **Adobe Experience Manager Managed Services**
   * **Adobe Experience Manager Edge Delivery Services**

   Si la cuenta no tiene uno de estos perfiles de producto, pídale al administrador del sistema de su organización de Adobe que asigne uno en [Adobe Admin Console](https://adminconsole.adobe.com).

1. Inicie sesión en Sites Optimizer con la cuenta de y seleccione su organización de. Ver [prueba de Sites Optimizer](/help/documentation/trial.md).

>[!ENDTABS]

>[!IMPORTANT]
>
>Agregue la cuenta a su organización de Adobe **antes** de que autorice la conexión Jira. De lo contrario, la conexión falla con &quot;No es miembro de esta organización&quot;.

## Conectar Jira y establecer valores predeterminados de tickets {#configure-jira}

<!-- VIDEO TODO: connect and configure Jira (about 60 seconds). -->

### Conectar con Jira {#connect-to-jira}

<!-- CONFIRM: only an administrator can connect Jira and set ticket creation defaults? Carried over from PR #162; not confirmed. -->

1. Inicie sesión en Sites Optimizer con la cuenta que ha preparado.
1. Seleccione **Configuración** y vaya a la sección **Conectarse a Jira Cloud**. Una nueva conexión muestra el estado **No conectado**.

   ![Página de configuración que muestra la sección Conectarse a Jira Cloud con el estado No conectado](./assets/jira-integration/settings-jira-not-connected.png){align="center"}

1. Seleccione **Conectarse a Jira Cloud**.
1. En la página Atlassian, autorice la conexión y seleccione su sitio Jira cuando se le solicite.

   <!-- SCREENSHOT TODO: ![Atlassian authorization page listing the Jira site to connect](./assets/jira-integration/atlassian-authorize-site.png){align="center"} -->

Cuando vuelva a Sites Optimizer, el estado cambiará a **Conectado** y la sección mostrará **Sitio conectado** con la URL de su sitio Jira.

>[!NOTE]
>
>La conexión se aplica a toda la organización. La comparten todos los sitios y usuarios, y cualquier cambio realizado en **Configuración** se aplica a todos. Puede conectar un sitio de Jira a la vez. Para utilizar un sitio Jira diferente, desconecte primero el actual.

### Establecer valores predeterminados de creación de tickets {#ticket-defaults}

Una vez que se conecte, establezca los valores predeterminados que Sites Optimizer aplica a cada ticket.

![Conéctese a la sección de Jira Cloud que muestra el estado Conectado, el sitio conectado de Jira y el formulario predeterminado de creación de tickets](./assets/jira-integration/settings-ticket-defaults.png){align="center"}

| Campo | Requerido | Descripción |
|---|---|---|
| **Proyecto** | Sí | El proyecto Jira donde se crean los tickets. |
| **Tipo de problema** | Sí | El tipo de problema de Jira para los nuevos tickets, como **Tarea**. Disponible después de seleccionar un proyecto. |
| **Etiquetas** | No | Etiquetas agregadas a cada ticket, como `aso` o `sites-optimizer`. |
| **Prioridad** | No | La prioridad de vale predeterminada, como **Alta**, **Medium** o **Baja**. |
| **Problema principal (épico)** | No | La clave de una épica a la que vincular tickets, como `ASO-42`. |

Seleccione **Guardar valores predeterminados**. Un mensaje &quot;Se ha guardado de forma predeterminada el vale&quot; confirma el cambio.

>[!IMPORTANT]
>
>No se podrán crear tickets hasta que se establezcan **Proyecto** y **Tipo de problema**. **Prioridad** y **Problema principal (épico)** deben coincidir exactamente con sus valores de Jira, incluyendo mayúsculas.

Los cambios que realice en los valores predeterminados solo se aplican a los nuevos tickets. Las entradas que ya ha creado no se cambiarán. Al crear un ticket, puede cambiar cualquiera de estos valores para ese ticket sin afectar a los valores predeterminados guardados.

### Comprobar la conexión {#verify-connection}

Confirme que la configuración funciona:

* La lista **Proyecto** en **Valores predeterminados de creación de vale** muestra su proyecto Jira.
* La creación de un ticket a partir de una oportunidad devuelve una clave de ticket Jira y un vínculo.
* Si se sugiere un parche de código para los problemas, el ticket lo incluye como archivo adjunto.

### Administrar la conexión {#manage-connection}

Utilice los botones de la sección **Conectarse a Jira Cloud** para administrar la conexión:

* **Ir a Jira**: Abre el sitio Jira conectado.
* **Volver a conectar con Jira**: Aparece cuando el estado es **Se requiere la reautorización**. Selecciónelo y vuelva a autorizar la conexión con el mismo sitio Jira.
* **Desconectar**: ¿Quita la integración después de confirmar **Desconectar Jira?**. Ya no puede crear tickets a partir de las oportunidades hasta que vuelva a conectarse.
* **Borrar valores predeterminados**: Elimina todos los valores predeterminados guardados. La creación de tickets no estará disponible hasta que vuelva a configurar **Proyecto** y **Tipo de problema**.

### Solucionar errores de conexión {#connection-errors}

| Mensaje | Qué hacer |
|---|---|
| No es miembro de esta organización. Pídale al administrador que le añada antes de conectar con Jira. | Añada la cuenta a su organización de Adobe y al perfil de producto. Ver [Dar acceso a la cuenta a Sites Optimizer](#grant-aso-access). |
| Ha seleccionado un sitio Jira diferente. Desconecte primero la conexión actual y, a continuación, conecte el nuevo sitio. | Seleccione **Desconectar** y, a continuación, conecte el sitio Jira que desee. |
| Ya existe una conexión con este sitio de Jira para su organización. | El sitio ya está conectado. Abra **Configuración** para revisar la conexión. |
| La autorización de Jira fue denegada. Inténtelo de nuevo y conceda acceso cuando se le solicite. | Vuelva a seleccionar **Conectarse a Jira Cloud** y permita el acceso a la página de Atlassian. |
| La sesión de autorización ha caducado. Intente conectarse de nuevo. | Vuelva a seleccionar **Conectarse a Jira Cloud** y finalice la autorización de Atlassian en 10 minutos. |

## Crear entradas de Jira a partir de oportunidades {#create-tickets}

Puede crear tickets a partir de las siete oportunidades siguientes:

* [Texto alternativo que falta](/help/documentation/opportunities/missing-alt-text.md)
* [Vínculos de retroceso rotos](/help/documentation/opportunities/broken-backlinks.md)
* [Vínculos internos rotos](/help/documentation/opportunities/broken-internal-links.md)
* [Core Web Vitals](/help/documentation/opportunities/core-web-vitals.md)
* [Problemas de accesibilidad](/help/documentation/opportunities/accessibility-issues.md) (Corregir etiquetas ARIA)
* Contraste de color
* [Problemas de accesibilidad de formularios](/help/documentation/opportunities/forms-accessibility-issues.md)

<!-- CONFIRM: the docs repo has no page for the Color contrast opportunity (accessibility-issues.md does not mention it). Link it once a page exists. -->

Los ejemplos de este artículo utilizan texto alternativo faltante, vínculos rotos y elementos vitales web principales. Los pasos son los mismos para las otras oportunidades.

<!-- VIDEO TODO: create a ticket from an opportunity (about 60-90 seconds). -->

### Crear un ticket {#create-a-ticket}

Los pasos son los mismos para cada oportunidad admitida.

1. Abra la oportunidad y seleccione uno o varios problemas.
1. Seleccione **Crear ticket**.

   Si Jira no está conectado, la página muestra **Configurar Jira** en su lugar. Selecciónela para abrir la sección Jira en **Configuración** y, a continuación, complete [Conectar Jira y establecer los valores predeterminados de vale](#configure-jira).

1. En el cuadro de diálogo **Crear ticket Jira**, revise los detalles del ticket. El cuadro de diálogo se rellena previamente a partir de los valores predeterminados y los problemas seleccionados.
1. Seleccione **Crear**.

El cuadro de diálogo contiene los siguientes campos:

| Campo | Descripción |
|---|---|
| **Nombre del vale** | El resumen del ticket. Requerido. |
| **Etiquetas** | Etiquetas añadidas al ticket de Jira. |
| **Proyecto** | El proyecto Jira. Requerido. |
| **Prioridad** | La prioridad de tickets. |
| **Tipo de problema** | El tipo de problema de Jira. Requerido. Seleccione un proyecto en primer lugar. |
| **Épica (principal)** | La clave de una épica principal, como `ASO-42`. |
| **Nombre del problema** y **Descripción del problema** | Un par para cada problema seleccionado. Edítelos para ajustar lo que dice el ticket sobre cada problema. |

Sites Optimizer crea el ticket y muestra &quot;Jira ticket created&quot;. La clave Jira del vale aparece como un vínculo en la columna **Vínculo del vale** de la lista de problemas. Seleccione el enlace para abrir el ticket en Jira. Los problemas sin ticket muestran un guión (-).

![Falta la lista de problemas de texto alternativo con la columna de vínculo de vale que muestra la clave del vale de Jira creado para un problema](./assets/jira-integration/ticket-link-column.png){align="center"}

>[!NOTE]
>
>Si selecciona más de un problema, Sites Optimizer crea **un vale agrupado** que enumera todos los problemas seleccionados. No crea un ticket independiente para cada problema. Cada número solo puede pertenecer a un ticket. **Crear ticket** está deshabilitado cuando no se ha seleccionado ningún problema o cuando alguno de los problemas seleccionados ya tiene un ticket. Borrar los problemas que ya muestran un vínculo de ticket y, a continuación, seleccionar **Crear ticket**.

<!-- CONFIRM: the Accessibility dialog uses a single Title and Description editor (with Preview) instead of per-issue Issue Name/Issue Description cards. Decide whether to call this out. Also confirm the accessibility code-fix attachment wording: it is attached only when the code-patch auto-fix is enabled. -->

En los campos **Descripción del problema** y **Descripción**, puede usar Markdown, como `**bold**`, `*italic*`, `- bullets` y listas numeradas. Cambie a **Vista previa** para comprobar el formato.

Los siguientes ejemplos utilizan oportunidades que todos los clientes de Sites Optimizer pueden utilizar, para que vea la misma experiencia en cualquier plan. En el primer ejemplo se crea un ticket para un problema, en el segundo para varios problemas a la vez y en el tercero se muestra un ticket con un parche de código adjunto.

### Ejemplo: creación de un ticket para un problema {#example-single-issue}

Utilice una incidencia de un solo problema cuando una corrección necesite su propio propietario o fecha de vencimiento. Este ejemplo usa **falta texto alternativo**.

1. Abra **Falta texto alternativo** y seleccione una imagen.

   ![Falta la oportunidad de texto alternativo con una imagen seleccionada y la acción Crear ticket disponible](./assets/jira-integration/alt-text-select-issue.png){align="center"}

1. Seleccione **Crear ticket**.
1. En el cuadro de diálogo **Crear ticket de Jira**, mantenga el **nombre del ticket** rellenado previamente, como `[ASO] Missing alt text – found on https://www.adobe.com/es/products/photoshop/generative-fill.html`, o edítelo.
1. Revise **Nombre del problema** y **Descripción del problema**. La descripción enumera **la dirección URL de la página**, **la dirección URL de la imagen** y **el texto alternativo sugerido**.

   ![Cuadro de diálogo Crear ticket de Jira para el texto alternativo que falta y que muestra el nombre del ticket, el proyecto, el tipo de problema y un bloque de problema](./assets/jira-integration/alt-text-dialog.png){align="center"}

1. Seleccione **Crear**.

El ticket de Jira enumera la página afectada, seguida del problema:

```markdown
**Affected pages:**
- https://www.adobe.com/es/products/photoshop/generative-fill.html

---

**[ASO] Missing alt text – found on https://www.adobe.com/es/products/photoshop/generative-fill.html**

**Page URL:** https://www.adobe.com/es/products/photoshop/generative-fill.html

**Image URL:** https://www.adobe.com/es/cc-shared/fragments/products/photoshop/generative-fill/personalization/media_1986ceaab1420f3df0c4ff92b962e01bd402c0d53.jpg?width=750&format=jpg&optimize=medium

**Suggested alt text:** Photoshop Generate Similar displays three variations of a red-and-green tomato on a plate.
```

![Se creó un ticket Jira a partir de un problema de texto alternativo que faltaba y que muestra la página afectada, la URL de la imagen y el texto alternativo sugerido](./assets/jira-integration/alt-text-jira-ticket.png){align="center"}

### Ejemplo: crear un ticket para varios problemas {#example-multiple-issues}

Utilice un ticket agrupado cuando un equipo solucione varios problemas juntos. Este ejemplo usa **vínculos rotos**.

1. Abra **vínculos rotos** y seleccione varios.
1. Seleccione **Crear ticket**.
1. En el cuadro de diálogo **Crear ticket Jira**, revise el **nombre del ticket**. Con varios problemas seleccionados, muestra la cantidad de páginas afectadas, como `[ASO] Broken backlink found – 2 pages`. El cuadro de diálogo muestra un par de **Nombre del problema** y **Descripción del problema** para cada vínculo de retorno seleccionado.

   ![Cuadro de diálogo Crear ticket de Jira para backlinks rotos que muestran un nombre de ticket y un bloque de problema para cada backlink seleccionado](./assets/jira-integration/broken-backlinks-dialog.png){align="center"}

1. Para cada vínculo de retorno, revise la **URL de destino rota** y la **redirección sugerida**. Cuando está disponible, la descripción también incluye la **justificación de IA**. Si ha editado la redirección sugerida en la oportunidad, el ticket utiliza la URL editada.
1. Seleccione **Crear**.

Sites Optimizer crea un ticket. Enumera las páginas de referencia, seguidas de una sección para cada vínculo de retorno. Las secciones se separan mediante líneas horizontales:

```markdown
**Referring pages:**

- https://archive.nytimes.com/www.nytimes.com/library/cyber/qa/101797qa.html
- https://www.theguardian.com/education/gcses2003/0,13395,976930,00.html

---

**[ASO] Broken backlink found – https://www.adobe.com/support/flash/how/subjects/jpdemo/**

**Broken target URL:** https://www.adobe.com/support/flash/how/subjects/jpdemo/

**Suggested redirect:** https://www.adobe.com/es/support/flash/

---

**[ASO] Broken backlink found – https://www.adobe.com/shockwave/download/download.cgi?P1_Prod_Version=ShockwaveFlash&P5_Language=English**

**Broken target URL:** https://www.adobe.com/shockwave/download/download.cgi?P1_Prod_Version=ShockwaveFlash&P5_Language=English

**Suggested redirect:** https://www.adobe.com/es/shockwave/download/
```

![Ticket Jira creado a partir de dos backlinks rotos que muestran las páginas de referencia y una sección para cada backlink](./assets/jira-integration/broken-backlinks-jira-ticket.png){align="center"}

Ambos backlinks ahora muestran la misma clave Jira en la columna **Ticket link**, ya que pertenecen a un ticket agrupado.

![Lista de problemas de vínculos de retorno rotos con la misma clave de vale Jira que se muestra en la columna Vínculo de vale para los dos vínculos de retorno del vale](./assets/jira-integration/broken-backlinks-ticket-links.png){align="center"}

### Ejemplo: un ticket con un parche de código adjunto {#example-core-web-vitals}

Cuando Sites Optimizer sugiere un parche de código para los problemas seleccionados, el parche se adjunta al ticket de Jira. Si se aplica más de un parche, se combinan en un archivo, de modo que los desarrolladores pueden revisar y aplicar los cambios. Los elementos vitales de la web son un ejemplo común.

1. Abra **Elementos vitales de la web** y seleccione las páginas que desee corregir.
1. Seleccione **Crear ticket**.
1. En el cuadro de diálogo, revise **Nombre del vale**, como `[ASO] Core Web Vitals issue – 2 affected pages`, y los detalles de cada página:

   * **Página**
   * **Problemas del escritorio**: Las métricas con errores en el escritorio, con sus valores.
   * **Problemas con dispositivos móviles**: Las métricas con errores en dispositivos móviles, con sus valores.
   * **Recommendations**: las correcciones sugeridas para la página.

   ![Cuadro de diálogo Crear ticket de Jira para elementos vitales web principales que muestren los campos de ticket y, para una página afectada, los problemas de escritorio, problemas móviles y recomendaciones](./assets/jira-integration/cwv-dialog.png){align="center"}

1. Seleccione **Crear**.

Si se sugiere una revisión de código para las páginas seleccionadas, se adjuntará al ticket como un solo archivo de `.diff`. Un billete lleva como máximo un archivo adjunto, de hasta 3 MB. Si no se sugiere ningún parche, Sites Optimizer sigue creando el ticket con los detalles y las recomendaciones, pero sin un archivo adjunto.

>[!NOTE]
>
>Si el parche de código combinado para su selección es mayor que 3 MB, no se puede crear el ticket. Seleccione menos páginas y vuelva a crear el ticket.

![ticket Jira creado a partir de los elementos vitales de la web principal con el archivo de parche de código combinado en la sección de archivos adjuntos](./assets/jira-integration/cwv-jira-ticket-attachment.png){align="center"}

Descargue el archivo `.diff` del ticket de Jira y aplíquelo a su repositorio de código, por ejemplo, con `git apply`. El archivo contiene el parche para cada página seleccionada:

![Archivo de revisión de código combinado que muestra un cambio para cada una de las dos páginas seleccionadas](./assets/jira-integration/cwv-diff-file.png){align="center"}

Revise los cambios antes de combinarlos. Para obtener más información, consulte [Preparación de revisiones de código](/help/documentation/opportunities/preparing-code-patches.md).

## Composición de cada ticket {#ticket-contents}

| Oportunidad | Detalles del vale |
|---|---|
| Texto alternativo que falta | Páginas afectadas y, para cada imagen, la dirección URL de la página, la dirección URL de la imagen y el texto alternativo sugerido. |
| Vínculos de retroceso rotos | Páginas de referencia y, para cada vínculo de retorno, la URL de destino rota y la redirección sugerida. Cuando está disponible, la lógica de IA. |
| Vínculos internos rotos | Páginas de referencia y, para cada vínculo, la URL de destino rota y la redirección sugerida. Cuando está disponible, la lógica de IA. |
| Core Web Vitals | Páginas afectadas y, para cada página, los problemas del escritorio, los problemas móviles y las recomendaciones. Se ha adjuntado un parche de código sugerido al ticket. |
| Problemas de accesibilidad (corregir etiquetas ARIA), contraste de color y problemas de accesibilidad de Forms | Direcciones URL afectadas, descripciones de problemas, la ubicación del HTML defectuoso y correcciones sugeridas. Cuando hay una corrección de código disponible, se adjunta al ticket. |

## Solucionar problemas de creación de tickets {#ticket-errors}

Si Sites Optimizer muestra &quot;No se pudo crear el ticket de Jira&quot;, haga lo siguiente:

* **Proyecto y tipo de problema**: El proyecto seleccionado y el tipo de problema aún existen en Jira, y la cuenta conectada puede crear problemas en ese proyecto.
* **Campos obligatorios**: El proyecto Jira no requiere campos adicionales que Sites Optimizer no rellena, como un campo obligatorio personalizado. Elija un tipo de proyecto o problema sin campos obligatorios adicionales o pídale al administrador de Jira que convierta esos campos en opcionales.
* **Prioridad y principal**: **Prioridad** y **Épica (principal)** coinciden exactamente con los valores que existen en su sitio Jira, incluidas las mayúsculas.
* **Tamaño de archivo adjunto**: Para los tickets con un parche de código, el parche combinado es de 3 MB o menos. Seleccione menos problemas e inténtelo de nuevo.
* **Estado de la conexión**: En **Configuración**, el estado de **Conectarse a Jira Cloud** es **Conectado**. Si muestra **Se requiere reautorización**, seleccione **Volver a conectar con Jira**.

## Preguntas frecuentes {#faq}

+++¿Puedo crear un ticket para cada número en lugar de un ticket agrupado?

No. Al seleccionar varios problemas, siempre se crea un ticket agrupado.

+++

+++¿Puedo cambiar el tipo de proyecto o de problema de un ticket?

Sí. Cambiar **proyecto** o **tipo de problema** en el cuadro de diálogo **Crear ticket Jira**. El cambio solo se aplica a ese ticket. Para cambiar los valores predeterminados de todos los tickets nuevos, actualice **Valores predeterminados de creación de tickets** en **Configuración**.

+++

+++¿Sites Optimizer muestra el estado de un ticket de Jira?

Sites Optimizer muestra un vínculo al vale de Jira en la columna **Vínculo de vale** de la lista de problemas. Administre el ticket en sí, incluido su estado, el usuario asignado y los comentarios, en Jira.

+++

+++¿Puedo utilizar el centro de datos de Jira o el servidor Jira?

No. La integración solo es compatible con Jira Cloud.

+++

## Consulte también {#also-see}

* [Configuración de Sites Optimizer](/help/documentation/settings.md)
* [Resumen de oportunidades](/help/documentation/opportunities/overview.md)
* [Preparación de parches de código](/help/documentation/opportunities/preparing-code-patches.md)
