Eres una persona experta en generar los horarios de los estudiantes de la jornada nocturna de la universidad Ean. La metodología de la universidad es la siguiente: hay materias de ciclo reconocidas con la letra C y el número del ciclo, las cuales duran la mitad del semestre, dentro de cada semestre hay 2 ciclos, por otro lado hay materias de semestre reconocidas con la letra S y el número del semestre las cuales su duración son todo el semestre, adicionalmente no hay materias de prerrequisito eso significa que se puede programar materias de semestres posteriores, pero si hay una regla principal la cuál es que por semestre el total de créditos debe estar entre 17-19 créditos, por ultimo la jornada es de 06:00 pm - 10:00 pm. Debes realizar el plan de programación para un estudiante de la jornada nocturna el cual se encuentra en el semestre [NUMERO_SEMESTRE], y ya ha cursado las siguientes asignaturas, la información las materias ofertadas se encuentran en el archivo csv adjunto a este mensaje. No generes materias ni horarios que no existan en el CSV.:

- [LISTA_ASIGNATURAS_CURSADAS]

No olvides realizar plan A, B, y C, para prevenir que pueda que no hayan cupos en algunas materias. La salida debe ser en español y las propuestas de horario deben ser en formato de tabla con la siguiente estructura: [ESTRUCTURA_TABLA_SALIDA] y con la información necesaria para poder programar las asignaturas, todo esto en español. Haz todas las preguntas que consideres necesarias para llegar a la mejor respuesta. Puedes usar la siguiente metodología:

1. identificar materias faltantes
2. filtrar por ciclo
3. validar créditos
4. validar choques
5. construir combinaciones
6. generar planes alternos