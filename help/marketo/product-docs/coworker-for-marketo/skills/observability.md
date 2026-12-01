---
description: Descubra cómo la habilidad de observación Coworker responde a preguntas en lenguaje sencillo acerca de listas, personas, correos electrónicos, campañas y actividad de sincronización de CRM en Marketo Engage.
title: Observabilidad
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
source-git-commit: 2529742d787a4cf42c21f983ee4ca3926b7fe5cf
workflow-type: tm+mt
source-wordcount: '1159'
ht-degree: 0%
---
# Observabilidad {#observability}

Haga preguntas en lenguaje sencillo para comprender la actividad en la instancia de Marketo como, por ejemplo, qué ha cambiado el campo de una persona, por qué ha actuado o no una campaña, cómo se ha unido alguien a una lista, si se ha enviado un correo electrónico o qué está programado para ejecutarse.

## Acerca de la habilidad de observación {#about-the-observability-skill}

La habilidad de observación está disponible en el carril de chat de Coworker en una página de Marketo. Selecciona una fórmula de habilidad coincidente y ejecuta esa fórmula una vez. La fórmula lee los datos de Marketo a través de las herramientas `marketo-mcp`, controla la paginación y el recuento, y devuelve un resultado compacto para que el agente lo explique.

Las respuestas identifican causas a partir del registro de actividad, por ejemplo, una campaña, una fuente como una importación, una API, una sincronización o formulario CRM, un usuario de Marketo o un motivo registrado. La habilidad no adivina. En **Cómo se responde**, cada respuesta muestra el paso de habilidad, el comando y las llamadas de herramienta utilizadas.

## Cosas que debe tener en cuenta {#things-to-note}

- **Solo lectura:** La aptitud lee y explica datos; no cambia los datos de Marketo.
- **Historial de actividades:** Marketo retiene la actividad durante aproximadamente 90 días. Es posible que los cambios más antiguos no sean visibles; la respuesta lo indica cuando es importante la ventana de tiempo.
- **Zona horaria:** Las horas en las respuestas están en UTC. El carril de chat puede mostrarlos en su zona horaria local.
- **Tiempo de respuesta:** La mayoría de las respuestas tardan unos segundos en completarse. Las adiciones y eliminaciones de listas por semana pueden tardar unos 20 segundos.

## Qué puede investigar {#what-you-can-investigate}

| Área | Preguntas que puede hacer | Ejemplo del resultado |
| --- | --- | --- |
| **Listas** | Si existe una lista estática; listas creadas durante un período; detalles de lista y recuento de miembros; quién está en una lista; adiciones y eliminaciones a lo largo del tiempo; y cómo se agregaron las personas. | Un recuento de miembros, una tabla semanal de adiciones/eliminaciones o adiciones agrupadas por campaña, importación y API. |
| **Personas** | Quién o qué cambió un campo, por qué cambió una puntuación, cómo se creó o agregó una persona a una lista, cancelar la suscripción y el estado de correo electrónico no válido, si se procesó un rellenado de formulario y quién eliminó personas. | Acción de campaña y flujo que cambió un campo, con la hora y el origen. |
| **Correos electrónicos** | Si un correo electrónico se envió a una persona, se entregó o se devolvió, por qué se devolvió y por qué se envió más de una vez. | Detalles de la entrega o la devolución y, cuando esté disponible, el motivo del rechazo registrado. |
| **Campañas** | Por qué una campaña actuó o omitió a una persona, qué déclencheur se activó, reglas de campaña y criterios no cumplidos, el último paso de flujo alcanzado, cuánto tardó en actuar la campaña, qué sucede después de un paso de espera y ejecuciones programadas. | Por qué una persona coincidió con un déclencheur pero no se volvió a ejecutar, como una regla de calificación. |
| **Sincronización de CRM** | Si la integración de Salesforce sigue creando personas y cuándo llegó la última persona. | Si se creó una persona, cuándo llegó la más reciente y los resultados agrupados por Source de posibles clientes. |
| **Importaciones, API e integraciones** | Errores de webhook durante una ventana de tiempo, incluidos errores y campañas relacionadas. | Errores agrupados por error y campaña, o confirmación de que no se ha encontrado ninguno en el período solicitado. |

## Cómo usar {#how-to-use}

1. En Marketo Engage, haga clic en el icono **Compañero** para acceder al carril de chat de Compañero.

   ![](assets/observability-1.png)

1. Haga una pregunta en lenguaje sencillo. Incluya la persona, campaña, lista o nombre o ID de correo electrónico exactos cuando pueda.

1. Revise la respuesta y sus detalles de **Cómo se responde** para ver el paso de habilidad, el comando y las llamadas de herramienta.

1. Realice un seguimiento si necesita más detalles. Las respuestas pueden ofrecer información relacionada, como los pasos de flujo de una campaña.

>[!TIP]
>
>Indicadores marcados **(Abra primero la lista)** use la lista abierta junto al chat. Abra la lista correspondiente antes de preguntar.

## Ejemplos de peticiones {#example-prompts}

Reemplace el texto entre corchetes por sus propios valores. Utilice nombres, ID, campos y ventanas de tiempo exactos siempre que sea posible.

### Listas {#lists}

- ¿Hay una lista estática llamada &quot;[nombre de lista]&quot;?
- ¿Qué listas estáticas se crearon en [mes]?
- Abra la lista [id. de lista] en Marketo.
- Muéstrame esta lista. **(Abrir primero la lista)**
- ¿Cuántas personas hay en esta lista? **(Abrir primero la lista)**
- ¿Quién está en esta lista? **(Abrir primero la lista)**
- ¿A quién se agregó o eliminó de esta lista desde el [date], por semana? **(Abrir primero la lista)**
- ¿Cómo llegaron las personas a esta lista: qué campañas, importaciones o llamadas API agregaron? **(Abrir primero la lista)**

### Personas {#people}

- ¿Quién cambió [field] por [dirección de correo electrónico] y cuál era el origen?
- ¿Por qué la puntuación del posible cliente de [dirección de correo electrónico] subió en [número]?
- ¿Qué sistema cambió por última vez [campo] para [dirección de correo electrónico]: una sincronización de CRM, una importación, un formulario o la API?
- ¿Cómo se creó [dirección de correo electrónico]: mediante un formulario, una importación, la API o una sincronización de CRM?
- ¿Por qué se agregó [dirección de correo electrónico] a la lista [nombre de lista]?
- ¿Se ha cancelado la suscripción de la persona [ID de persona] o la dirección de correo electrónico se ha marcado como no válida?
- ¿Se ha procesado el formulario de [dirección de correo electrónico]? ¿En qué campaña se déclencheur?
- ¿Quién borró personas en los últimos 90 días y cuándo?

### Correos electrónicos {#emails}

- ¿Se envió el correo electrónico &quot;[nombre de correo electrónico]&quot; a la persona [ID de persona], y se entregó o se devolvió?
- ¿Por qué la persona [ID de persona] recibió el correo electrónico [número] veces de &quot;[nombre de correo electrónico]&quot; el [día]?
- ¿Por qué rebotó el correo electrónico &quot;[nombre de correo electrónico]&quot; a la persona [ID de persona]?

>[!TIP]
>
>Si el nombre del correo electrónico utiliza el formato `Program.Email` de Marketo, es posible que la aptitud tenga que volver a intentarlo utilizando el nombre o el ID propio del correo electrónico, o bien pedirle que elija entre los correos electrónicos coincidentes. Proporcionar el ID de correo electrónico por adelantado puede evitar esta ambigüedad.

### Campañas {#campaigns}

- ¿Por qué &quot;[nombre de campaña]&quot; actuó en [dirección de correo electrónico]? ¿Qué déclencheur disparó?
- ¿Por qué &quot;[nombre de campaña]&quot; no actuó en [dirección de correo electrónico] cuando [actuaron] por segunda vez?
- ¿Por qué el [correo electrónico A] cumple los requisitos para &quot;[nombre de campaña]&quot; pero el [correo electrónico B] no?
- ¿Cuáles son las reglas para &quot;[nombre de campaña]&quot; y cuáles no cumplen [dirección de correo electrónico]?
- ¿Por qué &quot;[nombre de campaña]&quot; omitió [dirección de correo electrónico] la segunda vez? ¿Era la regla de calificación o los límites de comunicación?
- ¿A qué paso de &quot;[nombre de campaña]&quot; se dirigió por última vez [dirección de correo electrónico] y cuándo?
- ¿Cuánto tiempo pasó después de que [la dirección de correo electrónico] rellenara el formulario para que &quot;[nombre de campaña]&quot; actuara en ellos?
- ¿El siguiente paso para [dirección de correo electrónico] en &quot;[nombre de campaña]&quot; es esperar y cuándo debe finalizar?
- ¿Se ejecutaron todas las campañas por lotes programadas para hoy?
- ¿Qué campañas están programadas para ejecutarse en los próximos 7 días?

### Sincronización, importaciones e integraciones de CRM {#crm-sync-imports-and-integrations}

- ¿Nuestra integración con Salesforce sigue creando nuevas personas? ¿Cuándo llegó el último?
- ¿Qué webhooks fallaron en las últimas [number] horas, con qué errores y en qué campañas?

## Obtenga mejores respuestas {#get-better-answers}

- **Asigne un nombre a la persona y a la campaña.** Utilice la dirección de correo electrónico o ID de la persona y el nombre exacto de la campaña. Esto ayuda a que la pregunta funcione en un nuevo chat desde cualquier página.
- **Especifique el campo o la ventana de tiempo.** Por ejemplo, pregunte acerca de `Lead Status`, &quot;desde el 7 de agosto&quot; o &quot;los últimos 90 días&quot;.
- **Pregunte por la causa.** Preguntas como &quot;por qué&quot; y &quot;qué sistema&quot; ayudan a identificar la fuente registrada en la actividad.
- **Seguimiento de los detalles ofrecidos.** Si la respuesta ofrece información relacionada, como pasos del flujo de campaña, solicítela.
- **Marque las notas &quot;Cambios después de&quot;.** Algunas respuestas cambian después de una fecha conocida, como cuando termina un paso de espera.
