# Arquitectura de EvacreIA

Seis diagramas del flujo de aprendizaje, las reglas de recompensa y la integración del asistente.

[Inicio del caso](../README.md) · [Pantallazos](../galeria/README.md)

## Contexto

La interfaz consulta una API Express para obtener el perfil. MySQL conserva los estados de la ruta y OpenRouter provee el servicio de chat.

![Contexto del sistema y dependencias de EvacreIA.](contexto.svg)

## Ruta de aprendizaje

El panel presenta seis estaciones en orden. Completar una habilita la siguiente.

![Seis estaciones de EvacreIA con los puntos asignados a cada misión.](ruta.svg)

## Cierre de una misión

La API lee el estado de la misión dentro de una transacción. Si está activa, actualiza el XP, el nivel y los estados antes de devolver el resultado.

![Secuencia de solicitud, validación y guardado de una misión.](mision.svg)

## Reglas de progreso

La sesión identifica al participante. La API determina la recompensa según la estación y el nivel según el XP acumulado.

![Separación entre la solicitud del navegador y las reglas del servidor.](datos.svg)

## Asistente temático

La estación envía el tema y la pregunta. El servidor incorpora un contexto temático al solicitar la respuesta al proveedor.

![Flujo de una pregunta desde el chat hasta el proveedor de modelos.](asistente.svg)

## Alcance de las pruebas

La demostración usa la interfaz original y el servidor del proyecto. La base de datos y el proveedor externo se sustituyen por componentes de prueba.

![Componentes del escenario de demostración local.](validacion.svg)

[Decisiones técnicas](../decisiones.md) · [Pruebas e investigación](../validacion.md)
