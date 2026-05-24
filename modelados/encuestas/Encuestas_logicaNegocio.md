# Encuestas

## Listado de entidades

### encuesta **(ED)**

- encuesta_id **(PK)**
- nombre
- descripcion
- imagen
- fecha
- encuestas

### pregunta **(ED)**

- pregunta_id **(PK)**
- encuesta_id **(FK)**
- pregunta

### respuesta **(ED)**

- respuesta_id **(PK)**
- pregunta_id **(FK)**
- respuesta
- es_correcta

### encuestado **(ED)**

- encuestado_id **(PK)**
- nombre
- apellidos
- edad 
- email **(UQ)**

### resultado **(ED|EP)**

- resultado_id **(PK)**
- encuesta_id **(FK)**
- encuestado_id **(FK)**
- preguntas
- correctas


## Relaciones

1. Una **encuesta** _tiene_ **preguntas** (_1 a M_).
1. Una **pregunta** _tiene_ **respuestas** (_1 a M_).
1. Una **encuesta** _tiene_ **resultados** (_1 a M_).
1. Un **encuestado** _tiene_ **resultados** (_1 a M_).


## Reglas de Negocio

### encuesta

1. Crear una encuesta
1. Leer todas las encuestas
1. Leer una encuesta en particular
1. Actualizar una encuesta
1. Eliminar una encuesta dada una condicion en particular
1. Aumentar en 1 el valor del atributo encuestados cada que un encuestado complete la encuesta

### pregunta

1. Crear una pregunta
1. Leer todas las preguntas
1. Leer una pregunta en particular
1. Actualizar un pregunta
1. Eliminar una pregunta

### respuesta

1. Crear una respuesta
1. Leer todas las respuestas
1. Leer una respuesta en particular
1. Actualizar una respuesta
1. Eliminar una respuesta

### encuestado

1. Crear un encuestado
1. Leer todas los encuestados
1. Actualizar los datos de un encuestado
1. Eliminar un encuestado
1. Antes de crear un encuestado en la entidad, verificar mediante su email que no exista

### resultado

1. Crear un resultado
1. Leer todas los resultados
1. Leer un resultado en particular
1. Actualizar un resultado
1. Eliminar una resultado
1. Sacar el porcentaje de asertividad que tuvo el encuestado al realizar la encuesta

