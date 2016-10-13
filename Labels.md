## Development backlog
This labels indicates the current state process for backlog stories (issues) selection.

![Backlog labels](images/backlog_labels.png)

| Name | Description
| --- | ---
| _b-icebox_ | User stories that have been postponed for future development.
| _b-non-sprint_ | Cancelled user stories.
| _b1-gathering-requirements_ | User stories during the requirements gathering stage, this stage is used for getting requirements related to the user story.
| _b2-ready-to-discuss_ | User stories during the ready to discuss stage, this stage is used for the final discussion about how and what is required.
| _b3-sprint-cadidates_ | User stories ready to start the development stage.

##Usual
| Nombre      | Descripción
| :-------------: |:-------------
| _feature_| Utilice esta etiqueta para solicitar una **nueva** funcionalidad, característica o visualización: mejoras, ajustes mayores, refactorización de código.
| _bug_| Utilice esta etiqueta **siempre** acompañada de una [[etiqueta de alerta|https://github.com/SIB-Colombia/CBC/wiki/Labels#alert]] para reportar visualizaciones o comportamientos confusos o incorrectos de la plataforma o proceso.
| _duplicate_ | Utilice esta etiqueta para señalar que el _issue_ es un **duplicado** y puede resolverse con otras solicitud, pregunta o tarea. Luego de usarlo dirija en un comentario al _issue_ original.
| _question_| Utilice esta etiqueta para realizar una pregunta, informar un evento o solicitar una tarea y **no para solicitar o reportar características**.|

##Alert
| Nombre      | Descripción
| :-------------: |:-------------
| _A1_| **CRITICA** - El _issue_ reporta perdida de datos, errores significativos y caída de procesos cruciales que hacen que el sistema no responda. **Debe ser prioridad inmediata**.
| _A2_| **ALTA** - El _issue_ reporta funcionalidad incorrecta o ausente y en general todo lo que lleve a una experiencia de usuario confusa.
| _A3_ | **MEDIA** - El _issue_ reporta errores de visualización, formato y ortografía que pueden ser vistos por **todos** los usuarios.

##Check
| Nombre      | Descripción
| :-------------: |:-------------
| _invalid_ | El _issue_ no corresponde a un requerimiento nuevo o a un error, esta etiqueta debe ser usada cuando la _historia de usuario_ no es válida (no corresponde al funcionamiento esperado) o el _issue_ es inexistente.
| _wontfix_ | El _issue_ no se puede resolver. Se necesita una revisión especializada a fondo.