# Pruebas e investigación

[Inicio del caso](README.md) · [Pantallazos](galeria/README.md)

## Qué se comprobó

Se ejecutó en local la suite de **20 pruebas automatizadas** del repositorio. La demostración en navegador usa la interfaz original y el servidor del proyecto. El perfil se guarda en memoria durante la prueba y el proveedor del asistente se sustituye por una respuesta controlada.

| Comprobación | Resultado |
| --- | --- |
| Perfil inicial | Condición Física disponible y cinco estaciones bloqueadas. |
| Cierre de la primera misión | El panel muestra 150 XP y una estación completada. |
| Continuidad | Flexibilidad queda activa y se puede abrir desde el panel. |
| Reintento | La prueba automatizada confirma que volver a completar la misma misión conserva el XP. |
| Consulta temática | El chat envía la pregunta con el contexto de la estación y muestra la respuesta simulada. |

Los recursos externos se desactivaron durante la captura. La persistencia en una base MySQL real y la calidad de las respuestas del proveedor quedan fuera de esta validación local.

## Pregunta para una evaluación educativa

¿Separar el contenido en estaciones ayuda a que los estudiantes identifiquen su próximo paso? Una evaluación en aula podría observar cuántos retoman la ruta sin ayuda y contrastar el avance registrado con una breve actividad de comprensión. El estado de una misión sirve para observar navegación y participación. La comprensión requiere evaluación propia.
