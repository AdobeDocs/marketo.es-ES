---
unique-page-id: 8783322
description: Obtenga información sobre cómo ejecutar la herramienta Validar sincronización para comprobar la configuración de Microsoft Dynamics y Marketo. Consulte la lista de comprobación de siete pasos en Administración antes de establecer la conexión final.
title: Validar sincronización de [!DNL Microsoft Dynamics]
exl-id: 00297a8d-36c3-42f6-a9b8-4a8dd7c1f30d
feature: Microsoft Dynamics
TQID: 'https://experienceleague.adobe.com/np-8Y0EGZYlWX-hKe64kP-iEDVN4tDR-gmMdX4jmBdU'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
subfeature_v2:
  - id: d5c7388a-594e-4d15-9b39-98d6ce479e8b
    internal-label: Microsoft Dynamics
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '264'
ht-degree: 0%
---
# Validar sincronización de [!DNL Microsoft Dynamics] {#validate-microsoft-dynamics-sync}

>[!CAUTION]
>
>Si tienes Multi-Factor Authentication (MFA) habilitada para tu sincronización de [!DNL Dynamics], debes deshabilitarla para que [!DNL Dynamics] se sincronice correctamente con Marketo. Para obtener más información, comuníquese con [Soporte técnico de Marketo](https://experienceleague.adobe.com/support/v2/?lang=es).

## Ejecutar Validar sincronización en Marketo {#run-validate-sync-in-marketo}

Es muy importante ejecutar la herramienta Validar sincronización para asegurarse de que la sincronización de [!DNL Microsoft Dynamics] con Marketo esté configurada correctamente antes de establecer la conexión final entre ellas. El proceso genera una lista de comprobación de siete pasos de configuración que indican dónde existen problemas. Verificar que se hayan realizado correctamente puede ahorrar mucho tiempo más tarde.

1. Haga clic en la ficha **[!UICONTROL Admin]** y, a continuación, en el vínculo **[!DNL Microsoft Dynamics]** del área de integración.

   ![](assets/image2015-9-28-16-3a7-3a51.png)

1. Seleccione **[!DNL Microsoft]**.

   ![](assets/image2015-9-28-16-3a10-3a47.png)

1. Haga clic en la ficha **[!UICONTROL Validar configuración de sincronización]**.

   ![](assets/image2015-9-28-16-3a11-3a45.png)

1. Introduzca su nombre de usuario, contraseña y URL (el ID de cliente y el Secreto de cliente son opcionales). Haga clic en **[!UICONTROL Siguiente]** cuando haya terminado.

   ![](assets/four-1.png)

   >[!NOTE]
   >
   >Si ha realizado la sincronización anteriormente, **CRM** en el árbol izquierdo leerá **[!DNL Microsoft Dynamics]**, y es posible que los datos del formulario anterior se hayan rellenado previamente.

1. Si todo está bien, Validate Sync genera una lista de comprobación llena de marcas de verificación verdes ![—](assets/check.png).

   ![](assets/image2015-9-22-15-3a58-3a12.png)

1. Si ve un(a) ![—](assets/delete.png), entonces ese paso tiene un problema. Ver [Corrección [!DNL Dynamics] Problemas de sincronización de validación](/help/marketo/product-docs/crm-sync/microsoft-dynamics-sync/sync-setup/validate-microsoft-dynamics-sync/fix-dynamics-validation-sync-issues.md) para identificar y corregir el problema. A continuación, vuelva a ejecutar los pasos de validación de sincronización hasta que el resultado se parezca a la imagen anterior.

   >[!CAUTION]
   >
   >Actualmente no se admite la actualización de la zona protegida para la sincronización de [!DNL Marketo Dynamics]. Si necesita actualizar su zona protegida de CRM [!DNL Dynamics], se necesitará una nueva zona protegida de Marketo. Póngase en contacto con el administrador de éxito del cliente para obtener más información.

>[!MORELIKETHIS]
>
>[Corregir [!DNL Dynamics] Problemas de sincronización de validación](/help/marketo/product-docs/crm-sync/microsoft-dynamics-sync/sync-setup/validate-microsoft-dynamics-sync/fix-dynamics-validation-sync-issues.md)
