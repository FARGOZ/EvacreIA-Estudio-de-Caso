# Decisiones técnicas

[Inicio del caso](README.md) · [Arquitectura](arquitectura/README.md)

## El servidor calcula los puntos

La solicitud de cierre indica el número de estación. La API identifica al participante desde su sesión, consulta la recompensa configurada y calcula el nivel según los puntos acumulados.

## El XP y el desbloqueo se guardan juntos

El servidor comprueba el estado de la estación dentro de una transacción. Si está activa, registra la misión como completada y habilita la siguiente en la misma operación. Un segundo intento encuentra el estado ya actualizado y conserva el puntaje anterior.

## El asistente recibe un contexto temático

El navegador envía el tema junto con la pregunta. El servidor selecciona un contexto para orientar la respuesta de OpenRouter. El contexto es una instrucción al modelo y la explicación resultante se puede revisar con el material de la estación.

## Qué representa el avance

El indicador registra estaciones marcadas como completadas por el participante. Medir comprensión o desempeño físico requeriría evidencias adicionales y criterios de evaluación. La ruta entrega hasta 1.850 XP y los umbrales actuales reservan niveles superiores a ese total.

[Pruebas e investigación](validacion.md)
