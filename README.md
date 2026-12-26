<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/portada-oscuro.png">
  <img src="assets/portada-claro.png" width="100%" alt="EvacreIA · Educación Física por estaciones. Ilustración de una pista y sus puntos de avance.">
</picture>

<h1 align="center">¿Cómo se hace visible el avance en Educación Física?</h1>

<p align="center">EvacreIA organiza contenidos de Educación Física en seis estaciones. Un participante puede consultar su progreso, completar una misión y habilitar la siguiente. La plataforma integra un <strong>asistente de inteligencia artificial</strong> que apoya el proceso formativo al responder preguntas y aclarar conceptos de cada estación.</p>

<p align="center"><a href="galeria/README.md">5 pantallazos</a> &nbsp; · &nbsp; <a href="arquitectura/README.md">6 diagramas</a> &nbsp; · &nbsp; <a href="decisiones.md">Decisiones técnicas</a> &nbsp; · &nbsp; <a href="validacion.md">Pruebas e investigación</a></p>

## Autores

| Autor | Rol |
| --- | --- |
| Hugo Fabian Pérez Bernal | Formulador del proyecto y asesor técnico |
| Carlos Felipe Perea Martínez | Formulador del proyecto |
| [Farley Giovanni Gonzalez Londoño](https://github.com/FARGOZ) | Formulador del proyecto y desarrollador del aplicativo |

## De Condición Física a Flexibilidad

Alex Demo, un perfil ficticio, entra con **0 XP**. Condición Física está activa y las otras cinco estaciones aparecen bloqueadas. Dentro de la primera estación, Alex consulta el contenido y puede hacer una pregunta sobre las capacidades físicas.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/boceto-oscuro.png">
  <img src="assets/boceto-claro.png" width="100%" alt="Recorrido de EvacreIA. Abrir la estación, confirmar la misión y consultar el progreso.">
</picture>

![Panel inicial de EvacreIA con una estación activa y cinco bloqueadas.](galeria/ruta-inicial.png)

Al marcar la primera misión como completa, el servidor guarda **150 XP** y habilita **Flexibilidad**. El panel vuelve a cargar el perfil y muestra **1 de 6 estaciones completadas**.

![Panel de EvacreIA con 150 XP y la estación Flexibilidad habilitada.](galeria/progreso.png)

## Implementación

**HTML, CSS y JavaScript** para el recorrido web, **Node.js y Express** para la API, **MySQL** para guardar el progreso y **OpenRouter** para consultar un modelo de lenguaje con el contexto de la estación. La API valida la sesión y aplica una transacción al actualizar la experiencia, el nivel y el estado de las misiones.

![Arquitectura de EvacreIA con navegador, API, MySQL y proveedor del asistente.](arquitectura/contexto.svg)

Las imágenes muestran la interfaz original y un perfil de prueba. El escenario ejecuta el servidor de EvacreIA con datos en memoria y una respuesta de chat simulada.

[Ver el recorrido completo](galeria/README.md) · [Explorar la arquitectura](arquitectura/README.md) · [Revisar qué se comprobó](validacion.md)

---

<p align="center">
  <a href="https://github.com/FARGOZ"><img src="assets/fargoz.jpg" width="72" height="72" alt="Firma de FARGOZ"></a>
</p>
<p align="center">
  <strong>Farley Giovanni González Londoño</strong><br>
  Ingeniería de sistemas y diseño gráfico · Colombia<br>
  <a href="https://github.com/FARGOZ">GitHub</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/fargoz/">LinkedIn</a> &nbsp; · &nbsp; <a href="https://www.behance.net/FARGOZ">Behance</a>
</p>
