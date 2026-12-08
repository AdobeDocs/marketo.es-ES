---
description: Descubra cómo afecta la migración a AWS a su suscripción a Marketo Engage, incluido el calendario, los impactos esperados en el servicio y los pasos de preparación recomendados.
title: Migración de AWS
feature: Getting Started
exl-id: a4bb6c23-ec63-43ec-9fbe-b1cb3928f233
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: 7bfc0dc0-0151-5cd6-9a7c-88bf3d0d493c
    internal-label: Getting Started
source-git-commit: 3d6924894c5de2b13e55051eb7cb8a7544304e8a
workflow-type: tm+mt
source-wordcount: '1459'
ht-degree: 5%
---
# Migración de AWS {#aws-migration}

En los próximos meses, todas las suscripciones de Marketo Engage se migrarán de un centro de datos privado a la nube pública de AWS para mejorar la fiabilidad, la escalabilidad y la velocidad.

Recibirá un correo electrónico y una notificación en la aplicación aproximadamente 30 días antes de [su migración](#identify). Utilice esta guía para prepararse.

## Acciones recomendadas {#actions}

Durante la ventana de migración, todos los servicios de Marketo Engage no estarán disponibles. Recomendamos realizar los siguientes pasos para mitigar cualquier impacto en su negocio.

* **Evite crear o actualizar posibles clientes o personas** o ejecutar procesos que modifiquen los registros de personas.

* **No almacene en déclencheur los procesos de seguimiento**, ya que todas las campañas programadas se pausarán.

* **Deshabilite temporalmente cualquier integración** que envíe o reciba datos desde o hacia Marketo Engage.

* **Evite ejecutar** importaciones o exportaciones de datos o cualquier campaña importante de generación de clientes potenciales o personas.

* **Revise y actualice las listas de permitidos IP** para el inicio de sesión, el acceso a la API, el envío de correo electrónico, el seguimiento web y las integraciones (como la sincronización de CRM y los Webhooks).

* **Agregue nuevas direcciones IP** y mantenga sus direcciones IP actuales tal cual. Consulte la [tabla siguiente](#ip-addresses) para ver las direcciones IP que desea agregar.

## Impactos previstos en el servicio {#impacts}

Los impactos siguientes no requieren ninguna acción por su parte.

* **Las integraciones de CRM y los servicios de LaunchPoint** se deshabilitarán, pero se reanudarán automáticamente más tarde.
* **Las páginas de aterrizaje, los formularios y la recopilación de datos** no estarán disponibles y se mostrará un mensaje de mantenimiento (ver a continuación).

  ![Mensaje que ven sus clientes cuando acceden a sus páginas de aterrizaje de Marketo Engage durante el tiempo de inactividad](assets/maintenance-in-progress.png)

>[!IMPORTANT]
>
>Si usa [formularios externos](/help/marketo/product-docs/demand-generation/forms/form-actions/embed-a-form-on-your-website.md){target="_blank"} y desea evitar la pérdida de los datos de envío de formularios recopilados mientras Marketo Engage no está disponible durante la ventana de migración, póngase en contacto con el [Soporte técnico de Adobe](https://experienceleague.adobe.com/es/support){target="_blank"} **con al menos dos días hábiles** de antelación y proporcione el ID del formulario y el ID de Munchkin de su suscripción.

## Identificación del centro/pod de datos {#identify}

Antes de revisar la programación a continuación, [aprenda a identificar](/help/marketo/getting-started/things-to-know/system-status-notifications.md#identify){target="_blank"} en qué centro de datos y pod/servidor se encuentra su suscripción.

## Programación {#schedule}

Las nuevas fechas y la información del centro de datos/pod se añaden o cambian periódicamente, por lo que debe supervisar esta programación para ver si hay actualizaciones. No hay opción de exclusión ni de solicitar que la migración se mueva a una fecha diferente.

Si, por algún motivo, una migración no se ha realizado correctamente, se le notificará y Adobe la reprogramará.

+++Programación de 2026

### Julio de 2026 {#july-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Fecha</th>
   <th style="width:25%">Centro de datos/Pod</th>
   <th style="width:25%">Hora</th>
   <th style="width:25%">Estado</th>
  </tr>
  <tr>
   <td>8 de julio de 2026</td>
   <td>AB69<br>
   AB64</td>
   <td>17:00 PDT<br>
   18:00 PDT</td>
   <td>Completado<br>
   Completado</td>
  </tr>
  <tr>
   <td>9 de julio de 2026</td>
   <td>AB70</td>
   <td>17:00 PDT</td>
   <td>Completado</td>
  </tr>
  <tr>
   <td>11 de julio de 2026</td>
   <td>AB46</td>
   <td>10:00 PDT</td>
   <td>Completado</td>
  </tr>
  <tr>
   <td>13 de julio de 2026</td>
   <td>NLD101</td>
   <td>10:00 PDT</td>
   <td>Completado</td>
  </tr>
  <tr>
   <td>15 de julio de 2026</td>
   <td>NLD102<br>
   NLD104</td>
   <td>10:00 PDT<br>
   11:00 PDT</td>
   <td>Completado<br>
   Completado</td>
  </tr>
  <tr>
   <td>17 de julio de 2026</td>
   <td>NLD103<br>
   NLD105</td>
   <td>10:00 PDT<br>
   11:00 PDT</td>
   <td>Completado<br>
   Completado</td>
  </tr>
  <tr>
   <td>21 de julio de 2026</td>
   <td>AB54</td>
   <td>17:00 PDT</td>
   <td>Completado</td>
  </tr>
  <tr>
   <td>23 de julio de 2026</td>
   <td>AB48</td>
   <td>17:00 PDT</td>
   <td>Completado</td>
  </tr>
  <tr>
   <td>31 de julio de 2026</td>
   <td>AB43</td>
   <td>15:00 PDT</td>
   <td>Completado</td>
  </tr>
  </tbody>
</table>

### Agosto de 2026 {#aug-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Fecha</th>
   <th style="width:25%">Centro de datos/Pod</th>
   <th style="width:25%">Hora</th>
   <th style="width:25%">Estado</th>
  </tr>
  <tr>
   <td>12 de agosto de 2026</td>
   <td>AB61<br>
   AB17</td>
   <td>15:00 PDT<br>
   16:00 PDT</td>
   <td>Completado<br>
   Completado</td>
  </tr>
  <tr>
  <td>13 de agosto de 2026</td>
   <td>AB68</td>
   <td>16:00 PDT</td>
   <td>Completado</td>
  </tr>
  <tr>
   <td>20 de agosto de 2026</td>
   <td>AB42</td>
   <td>17:00 PDT</td>
   <td>Completado</td>
  </tr>
  <tr>
   <td>26 de agosto de 2026</td>
   <td><i>AB40</i><br>
   AB50</td>
   <td><i>5 p. m. PDT</i><br>
   18:00 PDT</td>
   <td><i>Pospuesto (fecha por determinar)</i><br>
   Completado</td>
  </tr>
  <tr>
   <td>28 de agosto de 2026</td>
   <td><i>AB53</i><br>
   AB56</td>
   <td><i>3 p. m. PDT</i><br>
   16:00 PDT</td>
   <td><i>Pospuesto (fecha por determinar)</i><br>
   Completado</td>
  </tr>
  </tbody>
</table>

### Septiembre de 2026 {#sep-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Fecha</th>
   <th style="width:25%">Centro de datos/Pod</th>
   <th style="width:25%">Hora</th>
   <th style="width:25%">Estado</th>
  </tr>
  <tr>
   <td>8 de septiembre de 2026</td>
   <td>AB01<br>
   AB02</td>
   <td>17:00 PDT<br>
   18:00 PDT</td>
   <td>Completado<br>
   Completado</td>
  </tr>
  <tr>
   <td>10 de septiembre de 2026</td>
   <td>AB03</td>
   <td>17:00 PDT</td>
   <td>Completado</td>
  </tr>
  <tr>
   <td>15 de septiembre de 2026</td>
   <td>AB05</td>
   <td>17:00 PDT</td>
   <td>Completado</td>
  </tr>
  <tr>
   <td>17 de septiembre de 2026</td>
   <td>AB07</td>
   <td>17:00 PDT</td>
   <td>Completado</td>
  </tr>
  <tr>
   <td>22 de septiembre de 2026</td>
   <td>AB09</td>
   <td>17:00 PDT</td>
   <td>Completado</td>
  </tr>
  <tr>
   <td>25 de septiembre de 2026</td>
   <td><i>AB10</i><br>
   AB11</td>
   <td><i>4 p. m. PDT</i><br>
   17:00 PDT</td>
   <td><i>Pospuesto (fecha por determinar)</i><br>
   Completado</td>
  </tr>
  <tr>
   <td>29 de septiembre de 2026</td>
   <td><i>AB14</i></td>
   <td><i>18:00 PDT</i></td>
   <td><i>Pospuesto (fecha por determinar)</i></td>
  </tr>
  </tbody>
</table>

### Octubre de 2026 {#oct-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Fecha</th>
   <th style="width:25%">Centro de datos/Pod</th>
   <th style="width:25%">Hora</th>
   <th style="width:25%">Estado</th>
  </tr>
  <tr>
   <td>1 de octubre de 2026</td>
   <td>AB16</td>
   <td>18:00 PDT</td>
   <td>Completado</td>
  </tr>
  <tr>
   <td>9 de octubre de 2026</td>
   <td>AB19<br>
   AB22</td>
   <td>16:00 PDT<br>
   17:00 PDT</td>
   <td>Completado<br>
   Completado</td>
  </tr>
  <tr>
   <td>16 de octubre de 2026</td>
   <td>AB23</td>
   <td>16:00 PDT</td>
   <td>Completado</td>
  </tr>
   <tr>
   <td>21 de octubre de 2026</td>
   <td>AB38</td>
   <td>17:00 PDT</td>
   <td>Completado</td>
  </tr>
  <tr>
   <td>22 de octubre de 2026</td>
   <td>AB51<br>
   AB52</td>
   <td>17:00 PDT<br>
   18:00 PDT</td>
   <td>Completado<br>
   Completado</td>
  </tr>
  <tr>
   <td>28 de octubre de 2026</td>
   <td>AB15<br>
   AB25</td>
   <td>17:00 PDT<br>
   18:00 PDT</td>
   <td>Completado<br>
   Completado</td>
  </tr>
  </tbody>
</table>

### Noviembre de 2026 {#nov-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Fecha</th>
   <th style="width:25%">Centro de datos/Pod</th>
   <th style="width:25%">Hora</th>
   <th style="width:25%">Estado</th>
  </tr>
  <tr>
   <td>6 de noviembre de 2026</td>
   <td>AB18</td>
   <td>16:00 PST</td>
   <td>Completado</td>
  </tr>
  <tr>
   <td>18 de noviembre de 2026</td>
   <td><i>SJ14</i></td>
   <td><i>17:00 PST</i></td>
   <td><i>Pospuesto (fecha por determinar)</i></td>
  </tr>
  <tr>
   <td>20 de noviembre de 2026</td>
   <td>AB44<br>
   SJ38</td>
   <td>17:00 PST<br>
   18:00 PST</td>
   <td>Completado<br>
   Completado</td>
  </tr>
  </tbody>
</table>

+++

<table>
 <tbody>
  <tr>
   <th style="width:25%">Fecha</th>
   <th style="width:25%">Centro de datos/Pod</th>
   <th style="width:25%">Hora</th>
   <th style="width:25%">Estado</th>
  </tr>
  <tr>
   <td>14 de enero de 2027</td>
   <td>SJ01<br>
   ABQ</td>
   <td>16:00 PST<br>
   17:00 PST</td>
   <td>Según lo programado<br>
   Dentro del horario</td>
  </tr>
  <tr>
   <td>20 de enero de 2027</td>
   <td>AB04<br>
   SJ19</td>
   <td>16:00 PST<br>
   17:00 PST</td>
   <td>Según lo programado<br>
   Dentro del horario</td>
  </tr>
  <tr>
   <td>22 de enero de 2027</td>
   <td>SJ27<br>
   AB21</td>
   <td>16:00 PST<br>
   17:00 PST</td>
   <td>Según lo programado<br>
   Dentro del horario</td>
  </tr>
  <tr>
   <td>27 de enero de 2027</td>
   <td>SJ03<br>
   AB12</td>
   <td>16:00 PST<br>
   17:00 PST</td>
   <td>Según lo programado<br>
   Dentro del horario</td>
  </tr>
  <tr>
   <td>29 de enero de 2027</td>
   <td>SJ39<br>
   SJ29</td>
   <td>16:00 PST<br>
   17:00 PST</td>
   <td>Según lo programado<br>
   Dentro del horario</td>
  </tr>
  </tbody>
</table>

## Direcciones IP que agregar {#ip-addresses}

Si su organización utiliza una lista de permitidos IP, un cortafuegos, una lista de control de acceso, un grupo de seguridad o cualquier otro servidor o servicio de terceros configurado para aceptar conexiones desde Marketo Engage, colabore con su departamento de TI para añadir las direcciones IP que se indican en la tabla siguiente para su centro de datos.

<table>
<tbody>
<tr>
  <th style="width:25%">Centro de datos</th>
  <th style="width:75%">Direcciones IP</th>
</tr>
<tr>
  <td>AB</td>
  <td>54.160.246.246<br>
  54.237.141.197<br>
  52.20.211.99</td>
</tr>
<tr>
  <td>NLD</td>
  <td>34.247.24.245<br>
18.200.201.81<br>
54.220.138.65</td>
</tr>
<tr>
  <td>SJ</td>
  <td>54.212.167.17<br>
35.165.244.220<br>
44.235.171.179</td>
</tr>
</tbody>
</table>

## Actualizaciones y asistencia {#support}

Para obtener la información más reciente, marque esta página como favorito.

Para obtener actualizaciones de estado, puede [suscribirse para recibirlas](https://experienceleague.adobe.com/es/docs/marketo/using/getting-started/things-to-know/system-status-notifications){target="_blank"} al inicio y al finalizar la migración. También puedes visitar [status.adobe.com](https://status.adobe.com/es){target="_blank"} durante tu ventana de migración.

Si tiene alguna pregunta, póngase en contacto con el Soporte técnico de Adobe a través del portal de soporte técnico en Admin Console o [Experience League](https://experienceleague.adobe.com/es/support){target="_blank"}.

## Preguntas frecuentes {#faq}

**¿Dónde se almacenan los datos?**

Todos los datos de usuario de Marketo se almacenan en Amazon Web Service (AWS). Marketo ha migrado su infraestructura de centros de datos físicos propios a la plataforma en la nube de nivel empresarial de AWS.

**¿Dónde se almacenan específicamente los datos personales?**

Los datos personales se almacenan en Amazon Aurora, el servicio de base de datos relacional totalmente gestionado de AWS. Aurora replica los datos de seis maneras en tres zonas de disponibilidad separadas dentro de la región de AWS para proteger los datos personales contra fallos de hardware, degradación del almacenamiento y eventos de infraestructura localizados.

**¿A quién pertenece el entorno de almacenamiento?**

La infraestructura de almacenamiento es propiedad de Amazon Web Service (AWS) y la gestiona. Adobe (Marketo) funciona como cliente de AWS bajo un modelo de responsabilidad compartida: AWS es responsable de la seguridad y disponibilidad de la infraestructura subyacente, mientras que Adobe es responsable de la seguridad de los datos y las aplicaciones que se ejecutan dentro de ella.

**¿Cuáles son los detalles completos sobre la producción, las ubicaciones de backup/recuperación ante desastres y la tecnología de almacenamiento?**

Marketo utiliza Amazon Aurora, un motor de base de datos relacional nativo de la nube totalmente administrado por AWS, como tecnología de base de datos principal. Aurora desvincula la computación y el almacenamiento, replicando automáticamente los datos de seis formas en tres zonas de disponibilidad dentro de la región de producción y requiriendo un quórum de cuatro copias para confirmar cualquier operación de escritura.

Aurora también realiza backups automáticos y continuos en Amazon S3 en tiempo real, lo que permite la recuperación en un momento dado (PITR) en cualquier segundo dentro de la ventana de retención configurada.

En este momento, la implementación Aurora de Marketo funciona dentro de una sola región de AWS, sin replicación entre regiones. Los datos de producción permanecen dentro de la infraestructura regional designada, y la recuperación ante desastres se proporciona a través de la redundancia del almacenamiento multi-AZ y los backups continuos de Aurora en lugar de la conmutación por error geográfica a una región secundaria. Esto puede evaluarse más a medida que la infraestructura de AWS de Marketo madure.

**¿Cómo se gestionan las cancelaciones de suscripción durante el tiempo de inactividad?**

Las cancelaciones de suscripción estándar y de lista (de clientes de correo electrónico) se siguen recibiendo y se procesarán poco después de la migración.

**¿Hay alguna alternativa para pausar campañas?**

Sí. Si desea evitar que las personas avancen pero no desea perder los datos entrantes, tenga en cuenta las siguientes opciones:

* Agregar un paso de opción: en lugar de deshabilitar la campaña, déjela activa, pero agregue un paso de flujo de espera [1&rbrace; o un paso inmediato de &quot;No hacer nada&quot; en la parte superior del flujo. &#x200B;](https://experienceleague.adobe.com/es/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/wait/wait-overview){target="_blank"}Establezca una [regla de opción](https://experienceleague.adobe.com/es/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/use-add-choice-in-a-flow-step){target="_blank"} que dirija a sus recursos a este estado pausado y luego actualice las reglas de opción cuando esté listo.
* Eliminar del flujo: si las personas ya han entrado en la campaña, pero es necesario detener su progreso, utilice la acción [Eliminar del flujo](https://experienceleague.adobe.com/es/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/remove-from-flow){target="_blank"} para extraerlas sin deshabilitar permanentemente el déclencheur de la campaña.
* Alternativa por lotes: Considere la posibilidad de convertir campañas de Déclencheur en campañas por lotes si no necesita una ruta instantánea o respuestas y solo desea procesar personas durante la noche o a intervalos programados.
