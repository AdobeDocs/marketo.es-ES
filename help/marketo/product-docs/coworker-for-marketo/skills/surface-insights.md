---
description: Descubra cómo Surface Insights le permite hacer preguntas en lenguaje sencillo a sus compañeros acerca de los informes de Marketo Engage, los análisis, el uso de los recursos y el estado de la entrega.
title: Perspectivas de superficie
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
source-git-commit: 93860bbe8ed1d8396c0d97692fe45609932cc060
workflow-type: tm+mt
source-wordcount: '1250'
ht-degree: 1%
---
# Perspectivas de superficie {#surface-insights}

Surface Insights le permite hacer preguntas acerca de sus datos de Marketo Engage en el lenguaje cotidiano a través de Coworker. Utilícela para explorar informes y análisis, investigar el uso de recursos y campañas y resumir resultados sin crear manualmente un informe o buscar a través de Marketo.

>[!NOTE]
>
>Surface Insights es de solo lectura: analiza y resume datos, pero no cambia posibles clientes, programas, campañas o recursos. Los resultados se limitan a los espacios de trabajo a los que puede acceder y los datos de los informes se actualizan diariamente.

## Antes de empezar {#before-you-begin}

Asegúrese de que:

- Surface Insights está habilitado para su suscripción a Marketo Engage.
- Ha iniciado sesión en la suscripción de Marketo Engage que desea consultar. El compañero debe poder verificar su sesión.
- Tiene acceso a los espacios de trabajo cuyos datos desea analizar.

La disponibilidad y las capacidades habilitadas pueden variar según la suscripción. Si Surface Insights o una funcionalidad específica no están disponibles, póngase en contacto con su administrador de Marketo o con el servicio de asistencia de Adobe.

## Acceso {#how-to-access}

1. En **Mi Marketo**, seleccione el mosaico **CX Enterprise Coworker for Marketo Engage**.

1. En el panel de chat de Coworker, haga su pregunta en un lenguaje sencillo. Incluya un periodo de tiempo cuando sea importante (por ejemplo, &quot;últimos 90 días&quot; o &quot;T1 2026&quot;).

1. Para invocar las perspectivas de superficie explícitamente, escriba `/surface-insights`.

1. Revise la respuesta, que puede incluir una tabla o un gráfico. Haga una pregunta de seguimiento para reducir o ampliar el análisis (por ejemplo, &quot;Ahora mostrar solo programas de seminarios web&quot; o &quot;Desglosar eso por mes&quot;).

## Lo que puede preguntar {#what-you-can-ask}

Surface Insights incluye varios tipos de preguntas. Las funcionalidades disponibles dependen de su suscripción de.

### Creación de informes y análisis {#reporting-and-analytics}

Pregunte por el rendimiento y la capacidad de envío del correo electrónico, los programas, los canales, los ingresos y la base de datos de posibles clientes. Por ejemplo:

- &quot;Diez correos electrónicos principales por tasa de clics para abrir en los últimos 90 días&quot;.
- &quot;Compare las tasas de éxito entre canales este año&quot;.
- &quot;Mostrar el coste por éxito de los programas de seminarios web&quot;.
- &quot;¿Qué programas influyeron más en la canalización?&quot;
- &quot;Resumir mi base de datos de posibles clientes: comercializables frente a no optados frente a no válidos&quot;.
- &quot;Nuevas oportunidades mensuales en los últimos 12 meses&quot;.

### Búsqueda de recursos y campañas {#asset-and-campaign-search}

Busque dónde se utilizan las campañas inteligentes, los campos, los correos electrónicos, las páginas de aterrizaje, los formularios y los fragmentos de código, o pregunte por su contenido. Esta capacidad se habilita por separado para cada suscripción. Si las preguntas sobre recursos no funcionan, pregunte al administrador de Marketo o al servicio de asistencia de Adobe si la búsqueda de recursos y campañas está habilitada.

Ejemplos de preguntas:

- &quot;¿En qué déclencheur de campañas inteligentes se rellena el formulario &#39;Contáctenos&#39;?&quot;
- &quot;¿Qué campañas cambian el estado del posible cliente en su flujo?&quot;
- &quot;¿Dónde se utiliza la puntuación de posibles clientes del campo?&quot;
- &quot;¿Qué correos electrónicos hemos creado esta semana?&quot;
- &quot;¿Qué páginas de aterrizaje siguen mencionando un dominio antiguo?&quot;

### Preguntas personalizadas {#custom-questions}

Si un informe preparado no se ajusta a su pregunta, el colaborador puede crear un análisis a partir de sus datos. Cada análisis se comprueba antes de ejecutarse y los resultados proceden de consultas validadas de solo lectura.

Por ejemplo: &quot;¿Qué porcentaje de posibles clientes de seminarios web pagados en el primer trimestre alcanzó el MQL en un plazo de 90 días?&quot;

### Comprobaciones de estado de entrega {#deliverability-health-checks}

Solicite una comprobación de estado de entrega para recibir un veredicto sobre el estado de entrega reciente. Los umbrales documentados son:

| Métrica | Umbral de veredicto |
| --- | --- |
| Tasa de salida hacia otro sitio dura | **Error** al 2% o más |
| Tasa de quejas de spam | **Error** al 0,1% o superior |
| Tasa de cancelación de la suscripción | **Advertencia** al 0,5% o superior |
| Tasa de envío | **Advertencia** inferior al 95% |

Por ejemplo, pregunte: &quot;Ejecute una comprobación de estado de entrega durante los últimos 30 días&quot;.

## Obtenga respuestas más útiles {#get-more-useful-answers}

- **Especificar un período de tiempo.** &quot;Últimos 30 días&quot; o &quot;T1 2026&quot; es más claro que &quot;recientemente&quot;.
- **Asigne un nombre al elemento al que se refiere.** Incluya el nombre del correo electrónico, programa, canal o campaña cuando lo sepa.
- **Pida un recuento cuando los resultados puedan ser extensos.** Por ejemplo: &quot;¿Cuántas campañas de déclencheur activas usan Person is Created?&quot;
- **Use nombres de la interfaz de Marketo.** El compañero entiende tanto &quot;Persona&quot; como &quot;Posible cliente&quot; en los nombres de campaña y de campo.
- **Comprobar la actualización de los datos.** Los datos se actualizan diariamente, por lo que es posible que la actividad de hoy aún no aparezca.
- **Preguntas limitadas sobre el acceso al área de trabajo.** Si no puede acceder a todos los espacios de trabajo activos, pregunte por un espacio de trabajo al que pueda acceder en lugar de solicitar un informe completo del espacio de trabajo.

## Acceso a los datos y limitaciones {#data-access-and-limitations}

### Acceso a Workspace {#workspace-access}

Los resultados incluyen solo los datos de los espacios de trabajo a los que puede acceder. Algunos informes abarcan todos los espacios de trabajo y están disponibles únicamente para los usuarios que pueden acceder a todos los espacios de trabajo activos. Si no tiene acceso a todos los espacios de trabajo, formule una pregunta más concreta acerca de un espacio de trabajo al que pueda tener acceso o pídale a un administrador que ejecute el informe.

### Actualización y fechas de los datos {#data-freshness-and-dates}

- Los resultados reflejan la actualización diaria más reciente; es posible que la actividad de hoy aún no aparezca.
- Los filtros de fecha de creación son fiables. Los filtros actualizados pueden ser inexactos para algunos tipos de recursos, incluidas las páginas de aterrizaje y los fragmentos. Para preguntas como &quot;creado esta semana&quot;, utilice un filtro de fecha de creación.
- Las búsquedas de Campaign no filtran por cambios recientes. Pida campañas creadas después de una fecha especificada en su lugar.

### Búsqueda de contenido de recursos {#asset-content-search}

La búsqueda de texto dentro de los recursos abarca el contenido de página de aterrizaje. No busca cuerpos ni asuntos de correo electrónico y no encuentra tokens de personalización. Para encontrar el uso del token, pregunte qué recursos utilizan un token específico.

Si el Compañero indica que los datos de recursos aún no están disponibles, es posible que los datos de recursos de la suscripción se sigan cargando. Vuelva a intentarlo más tarde o póngase en contacto con el Soporte técnico de Adobe.

## Resolución de problemas {#troubleshooting}

| Lo que ve | Qué hacer |
| --- | --- |
| Su compañero afirma que las herramientas de creación de informes están desactivadas en este entorno. | Es posible que Surface Insights no esté habilitado para su suscripción. Póngase en contacto con su administrador de Marketo o con el servicio de asistencia de Adobe. |
| El compañero no puede comprobar su acceso a la suscripción. | Cierre la sesión de Marketo Engage, vuelva a iniciarla e inténtelo de nuevo. Si el problema persiste, póngase en contacto con el Soporte técnico de Adobe. |
| &quot;No tiene acceso al espacio de trabajo &#39;X&#39;.&quot; | Pregunte por un espacio de trabajo al que pueda acceder o solicite acceso al administrador. |
| &quot;Este informe aún no está disponible con acceso con ámbito de espacio de trabajo&quot;. | El informe abarca todos los espacios de trabajo y requiere acceso a todos los espacios de trabajo activos. Haga una pregunta más concreta o pídale a un administrador que la ejecute. |
| &quot;Los datos solicitados no están disponibles&quot; o &quot;El acceso a los datos solicitados está restringido.&quot; | Es posible que los datos no estén disponibles para su suscripción. Pruebe un intervalo de tiempo diferente o póngase en contacto con el Soporte técnico de Adobe. |
| &quot;Los datos de los informes no están disponibles temporalmente.&quot; | Vuelva a intentarlo en unos minutos. |
| Las preguntas sobre recursos devuelven &quot;La búsqueda de recursos no está habilitada para esta suscripción&quot;. | Solicite a su administrador o al servicio de asistencia de Adobe que activen la búsqueda de recursos y campañas. |
| Resultados diferentes de lo que esperabas. | Compruebe el intervalo de fechas y el espacio de trabajo, confirme que los datos se han actualizado y compárelos con el mismo informe en Marketo Engage. Si la diferencia persiste, póngase en contacto con el Soporte técnico de Adobe e indique su pregunta y la hora aproximada. |

## Ejemplos de preguntas {#example-questions}

Utilice estas indicaciones como punto de partida. Reemplace fechas y nombres con valores relevantes para su suscripción a Marketo Engage.

### Rendimiento y capacidad de envío de correo electrónico {#email-performance-and-deliverability}

- &quot;Muéstreme el estado del correo electrónico de los últimos 90 días&quot;.
- &quot;Diez correos electrónicos principales por tasa de clics para abrir en los últimos 90 días&quot;.
- &quot;Ejecute una comprobación de estado de entrega durante los últimos 30 días&quot;.
- &quot;Mostrar las tasas de devolución y quejas por dominio de destinatario&quot;.
- &quot;¿Cuántos posibles clientes no han participado en 180 días?&quot;

### Programas, canales e ingresos {#programs-channels-and-revenue}

- &quot;¿Qué programas adquirieron la mayor cantidad de leads en el último año?&quot;
- &quot;Compare las tasas de éxito entre canales este año&quot;.
- &quot;Mostrar el coste por éxito de los programas de seminarios web&quot;.
- &quot;¿Qué programas influyeron más en la canalización?&quot;

### Base de datos de posibles clientes {#lead-database}

- &quot;Resumir mi base de datos de posibles clientes: comercializables frente a no optados frente a no válidos&quot;.
- &quot;¿De dónde vienen mis pistas?&quot;
- &quot;¿Qué fuentes tienen las peores tasas de correo electrónico no válido?&quot;
- &quot;Nuevas oportunidades mensuales en los últimos 12 meses&quot;.

### Gobernanza de campañas, campos y recursos {#campaign-field-and-asset-governance}

- &quot;¿En qué déclencheur de campañas inteligentes se rellena el formulario &#39;Contáctenos&#39;?&quot;
- &quot;¿Qué campañas cambian el estado del posible cliente en su flujo?&quot;
- &quot;¿Dónde se utiliza la puntuación de posibles clientes del campo?&quot;
- &quot;¿Qué correos electrónicos hemos creado esta semana?&quot;
- &quot;¿Qué páginas de aterrizaje siguen mencionando un dominio antiguo?&quot;
