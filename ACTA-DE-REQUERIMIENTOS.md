
[Acta de Requerimientos Grupo 6.pdf](https://github.com/Afresser07/Proyecto/files/14706173/Acta.de.Requerimientos.Grupo.6.pdf)


`**Acta de requerimientos para el proyecto gestionador de actividades de clase - notas para el docente Uchi Ta**`

21/03/2024

|ANALISTAS|REVISORES|
|---|----|
|1. Linda Michell Ramírez Delgado|1. Santiago Aguirre Guayara|
|2. Julián David Ávila Calderón|2. Jennifer López Vanegas|


**Objetivo**

El presente documento tiene como objetivo establecer el registro de los requerimientos acordados y sus respectivas  funcionalidades para el desarrollo de un sistema de gestión de actividades y notas.  Este sistema servirá como una herramienta integral para estudiantes y profesores, facilitando la organización y seguimiento de las tareas académicas y el registro de las notas correspondientes.

**Requerimientos Finales:**

1. El profesor debe poder registrarse (ingresa nombre, correo electrónico y código (este será la contraseña del perfil) e iniciar sesión utilizando su correo electrónico y contraseña. Después del registro, el profesor debe poder iniciar sesión con las credenciales proporcionadas.

2. Desde el perfil del profesor, se debe tener la capacidad de registrar estudiantes (deben ser registrados con su nombre, código y correo electrónico). Después del registro, los estudiantes deben poder acceder a la página utilizando sus credenciales (correo electrónico y código del estudiante (la cual es la contraseña)).

3. Guardar la información de los estudiantes (nombre, código, correo del estudiante), la información del profesor (nombre, código y correo electrónico), de la asignatura (nombre, código, profesor a cargo y los estudiantes inscritos en la asignatura.), y las calificaciones (la nota, el código de la actividad, el código del estudiante y la fecha de calificación).

4. Para agregación o modificación de notas y/o actividades se debe tener en cuenta las fechas, esto debido a que se cuenta con un tiempo determinado para agregar, eliminar o modificar las calificaciones y/o actividades del estudiante (Este tiempo va de acuerdo a la duración de cada corte (establecido por el profesor) que asigna la fecha de apertura y cierre, se podrá modificar hasta 3 días después como máximo de la fecha de cada corte).

5. Para los estudiantes, se debe visualizar en la página (producto/proyecto) todos los cambios que realice el profesor encargado de la asignatura (las notas y las actividades), sin embargo, no pueden realizar cambios. Por otro lado, el profesor debe poder asignar calificaciones a los estudiantes para cada actividad y visualizar los cambios.

6. Cada corte tiene un máximo de calificación de 10 puntos y un mínimo de 0 puntos, donde habrá actividades externas e internas de clase (estas se definirán por el profesor). Las actividades pueden quitar ciertos puntos a la nota del estudiante, pero el valor mínimo de la nota debe ser 0, es decir, se debe contabilizar la cantidad de puntos que se pueden quitar en una actividad del corte, esto debido a que el profesor no pueda quitar más de 10 puntos al estudiante en el corte.

7. Cuando se desee visualizar las calificaciones finales del corte, el sistema debe calcular automáticamente la sumatoria total de puntos de todas las actividades del corte más su promedio. Y al finalizar el semestre se verá la nota total de la asignatura por medio de sumatoria y promedio de todos los cortes (teniendo en cuenta los porcentajes de cada corte [corte 1: 30%, corte 2: 30%, corte 3: 40%]

8. El profesor debe tener la capacidad de crear nuevas asignaturas en el sistema, al crear una asignatura, el profesor debe proporcionar el nombre de la asignatura, un código único para la asignatura y registrar los estudiantes estarán inscritos en ella; Una vez creada, la asignatura debe aparecer en la lista de asignaturas del profesor y estar disponible para que los estudiantes se inscriban en ella. Además, solo el profesor que creó la asignatura puede modificar sus detalles, como el nombre o el código, posteriormente.

9. El sistema debe permitir que el profesor que ha creado una asignatura pueda crear y gestionar actividades dentro de esa asignatura. Esta funcionalidad permite al profesor diseñar y asignar tareas específicas para evaluar el progreso de los estudiantes en la asignatura. Al crear una actividad, el profesor debe poder especificar nombre de la actividad, fecha de creación de la actividad y puntos o valor asignado a la actividad. Además, el sistema debe validar que el profesor pueda realizar los cambios teniendo en cuenta la fecha de inicio y final del corte. Una vez creada, la actividad debe estar asociada automáticamente con la asignatura correspondiente y estar disponible para los estudiantes inscritos en esa asignatura, y así las actividades creadas por el profesor deben ser visibles para los estudiantes inscritos en la asignatura.

![Screenshot 2024-03-21 144145](https://github.com/Afresser07/Proyecto/assets/159496441/d4ec7590-38c1-4b80-a1dd-ffc53b3e6356)





