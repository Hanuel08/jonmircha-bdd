# Sistema Entrena Tu _Glamour_

## Requisitos del Sistema

- Registrar participantes para el evento Entrena tu _Glamour_.
- El evento tendrá 4 disciplinas: _KickBoxing_, Pilates, Yoga y Zumba.
- Cada disciplina tendrá 3 bloques de horarios:
  - Bloque 1 de 9:00 a 12:00
  - Bloque 2 de 14:00 a 17:00
  - Bloque 3 de 18:00 a 21:00
- Cada actividad tendrá un máximo de 10 participantes, excepto Yoga que tendrá 20.
- Cada participante sólo se podrá registrar a una sóla actividad.

## Listado de Entidades

### participante **(ED)**

- participante_id **(PK)**
- email **(UQ)**
- nombre
- apellido
- fecha_nacimiento

### actividad **(EC)**

- actividad_id **(PK)**
- actividad
- cupo

### registro **(EP)**

- registro_id **(PK)**
- participante_id **(FK)**
- actividad_id **(FK)**
- horario_id **(FK)**

### horario **(EC)**

- horario_id **(PK)**
- horario
- bloque




## Relaciones

1. Un **participante** crea un **registro** (_1 - 1_).
1. Una **actividad** se asigna a un **registro** (_1 - M_).
1. Un **horario** se asigna a un **registro** (_1 - M_)



## Reglas de Negocio


### participante

1. Crear un participante.
1. Leer todos los participantes.
1. Leer un participante en particular.
1. Actualizar un participante.
1. Eliminar un participante.

### actividad

1. Crear una actividad.
1. Leer todos las actividades.
1. Leer una actividad en particular.
1. Actualizar una actividad.
1. Eliminar una actividad.

### registro

1. Crear una registro.
1. Leer todos los registro.
1. Leer una registro en particular.
1. Actualizar un registro.
1. Eliminar una registro.

### horario

1. Crear un horario.
1. Leer todos los horarios.
1. Leer un registro en horarios.
1. Actualizar un horario.
1. Eliminar un horario.

### Lógica y validaciones de requisitos

- Registrar un participante implica:
  - Validar cupo de la actividad.
  - Insertar datos a las entidades participante y actividad.
  - Restarle uno al atributo cupo de la entidad actividad.
- Listar actividades
- Eliminar participante implica:
  - Eliminar datos a las entidades participante y registros.
  - Sumarle uno al atributo cupo de la entidad actividades.
