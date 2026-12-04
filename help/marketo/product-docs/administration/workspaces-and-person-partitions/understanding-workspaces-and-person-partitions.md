---
unique-page-id: 2360309
description: Descubra cómo los espacios de trabajo organizan los recursos de marketing y cómo las particiones de persona actúan como bases de datos independientes.
title: Explicación de espacios de trabajo y particiones de personas
exl-id: 27d00a0d-ebf1-4dff-b41e-1644ec9dbd28
feature: Partitions, Workspaces
TQID: 'https://experienceleague.adobe.com/Ex-WBSNYTFvevcwryuO4CzUsg79nOmjkVx4WMUx9nqA'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
  - id: b4e49ca2-9149-5443-90e6-11978bb87c2f
    internal-label: Partitions
  - id: fffc2f21-ba05-5d98-924c-16da987a5b69
    internal-label: Workspaces
subfeature_v2:
  - id: d0251300-e25f-466f-9856-7e11ce8fa7aa
    internal-label: Smart lists
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '547'
ht-degree: 74%
---
# Explicación de espacios de trabajo y particiones de personas {#understanding-workspaces-and-person-partitions}

## Espacios de trabajo {#workspaces}

>[!CAUTION]
>
>La configuración de los espacios de trabajo puede ser compleja. Póngase en contacto con el [Soporte técnico de Marketo](https://experienceleague.adobe.com/support/v2/?lang=es) para averiguar si son adecuados para usted.

Los espacios de trabajo son áreas independientes en Marketo que contienen recursos de marketing como programas, páginas de aterrizaje, correos electrónicos y mucho más. Pueden ser utilizados por varias personas. Cada usuario tiene acceso a uno o más espacios de trabajo.

>[!NOTE]
>
>**Ejemplo**
>
>Algunas razones por las que podría utilizar un espacio de trabajo:
>
>* Geografía: los departamentos de marketing de Europa, Asia y América del Norte tienen cada uno un espacio de trabajo
>* Unidad de negocio: [!DNL Quicken], [!DNL Quickbooks] y [!DNL TurboTax] tienen cada uno un espacio de trabajo
>
>En cada caso, la separación se debe a que los recursos de marketing son completamente diferentes. Si comparten recursos de marketing, es posible que los espacios de trabajo no sean la herramienta adecuada para usted.

>[!NOTE]
>
>Aprenda a [crear un nuevo espacio de trabajo](/help/marketo/product-docs/administration/workspaces-and-person-partitions/create-a-new-workspace.md).

## Uso compartido entre espacios de trabajo {#sharing-across-workspaces}

Los siguientes pasos explican cómo compartir recursos entre espacios de trabajo. Funciona igual con todo lo que desee compartir; este ejemplo muestra segmentaciones.

>[!NOTE]
>
>La carpeta principal que contiene los recursos es la única carpeta que se puede compartir, no las carpetas secundarias.

1. Haga clic en la **[!UICONTROL base de datos]**.

   ![](assets/understanding-workspaces-and-person-partitions-1.png)

1. Haga clic con el botón derecho en la carpeta Segmentación y luego haga clic en **[!UICONTROL Nueva carpeta]**.

   ![](assets/understanding-workspaces-and-person-partitions-2.png)

1. Póngale un nombre a la carpeta y haga clic en **[!UICONTROL Crear]**.

   ![](assets/understanding-workspaces-and-person-partitions-3.png)

1. Mueva los recursos que desee compartir a esa carpeta.

   ![](assets/understanding-workspaces-and-person-partitions-4.png)

1. Haga clic con el botón derecho en la carpeta y seleccione **[!UICONTROL Compartir carpeta]**.

   ![](assets/understanding-workspaces-and-person-partitions-5.png)

1. Seleccione los espacios de trabajo con los que desea compartir la carpeta y haga clic en **[!UICONTROL Guardar]**. El cuadro de diálogo Compartir carpeta solo muestra los espacios de trabajo para los que tenga permiso de visualización.

   ![](assets/understanding-workspaces-and-person-partitions-6.png)

   >[!NOTE]
   >
   >La carpeta de origen ahora tendrá una pequeña flecha verde, que indica que se compartió. En el espacio de trabajo compartido, la carpeta tiene un candado para indicar que es de solo lectura.

Puede compartir estos elementos en varios espacios de trabajo.

* Plantillas de correo electrónico
* Plantillas de página de aterrizaje
* Modelos
* Campañas inteligentes
* [Listas inteligentes](/help/marketo/product-docs/core-marketo-concepts/smart-lists-and-static-lists/using-smart-lists/reference-a-list-or-smart-list-across-workspaces.md)
* [Segmentación](/help/marketo/product-docs/administration/workspaces-and-person-partitions/share-segmentations-across-workspaces-and-partitions.md)
* Fragmentos

## Clonación entre espacios de trabajo {#cloning-across-workspaces}

Para los recursos que no son plantillas, se recomienda clonarlos como recursos locales dentro de un programa. Con el nivel de acceso adecuado, puede arrastrar y soltar estos recursos en otro espacio de trabajo:

* Programas
* Correos electrónicos
* Páginas de aterrizaje
* Formularios

>[!IMPORTANT]
>
>Aunque todos los elementos enumerados anteriormente se pueden clonar entre los espacios de trabajo, los mensajes de correo electrónico, los formularios y las páginas de aterrizaje _deben estar dentro de un programa_ en el momento de la clonación.

>[!NOTE]
>
>Al clonar recursos que tienen plantillas, dichas plantillas deben compartirse con el espacio de trabajo de destino.

## Mover recursos a otros espacios de trabajo {#moving-assets-to-other-workspaces}

Para mover recursos a un nuevo espacio de trabajo, colóquelos en una carpeta y arrastre la carpeta hasta el otro espacio de trabajo.

>[!NOTE]
>
>Un programa que contiene miembros no se puede mover de un área de trabajo a otra.

## Particiones de personas {#person-partitions}

Las particiones de personas actúan como bases de datos independientes. Cada partición tiene su propio grupo de personas que no se desduplica ni se mezcla con otras particiones. Si el caso práctico comercial requiere registros duplicados con la misma dirección de correo electrónico, comuníquese con [Soporte técnico de Marketo](https://experienceleague.adobe.com/support/v2/?lang=es).

Puede asignar particiones de personas a [espacios de trabajo](create-a-new-workspace.md) con las siguientes configuraciones:

* partición de un espacio de trabajo a una persona (1:1)
* un espacio de trabajo a muchas particiones de personas (1:x)
* varios espacios de trabajo para una partición de persona (x:1)

>[!NOTE]
>
>Razones por las que utilizaría una partición de personas:
>
>* Los espacios de trabajo no solo tienen recursos diferentes, sino que tampoco comparten personas
>* Desea duplicados por otros motivos empresariales

>[!CAUTION]
>
>Las particiones de personas no interactúan entre sí, por lo que debe tener cuidado al configurarlas.

>[!NOTE]
>
>Obtenga información acerca de cómo [crear una partición de personas](/help/marketo/product-docs/administration/workspaces-and-person-partitions/create-a-person-partition.md).
