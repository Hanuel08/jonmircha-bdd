# Saint Seiya

## Listado de Entidades

### personaje **(ED)**

- personaje_id **(PK)**
- nombre
- armadura **(FK)**
- signo **(FK)**
- nacimiento
- pais **(FK)**
- entrenamiento **(FK)**
- maestro **(FK)**
- ejercito **(FK)**
- rango **(FK)**
- foto
- canonico 

### armadura **(ED|EC)**

- armadura_id **(PK)**
- armadura
- armadura_tipo **(FK)**

### armadura_tipo **(ED|EC)**

- armadura_tipo_id **(PK)**
- armadura_tipo

### armadura_version **(ED|EP)**

- armadura_version_id **(PK)**
- armadura_id **(FK)**
- version 
- foto

### signo **(EC)**

- signo_id **(PK)**
- signo

### pais **(EC)**

- pais_id **(PK)**
- pais

### ejercito **(EC)**

- ejercito_id **(PK)**
- ejercito

### rango **(EC)**

- rango_id **(PK)**
- rango

### tecnica **(EC)**

- tecnica_id **(PK)**
- tecnica

### tecnica_x_personaje **(EP)**

- txp_id **(PK)**
- personaje_id **(FK)**
- tecnica_id **(FK)**

### franquicia **(EC)**

- franquicia_id **(PK)**
- franquicia

### franquicia_x_personaje **(EP)**

- fxp_id **(PK)**
- franquicia_id **(FK)**
- personaje_id **(FK)**

### medios **(EC)**

- medio_id
- medio

### medio_x_personaje **(EP)**

- mxp_id **(PK)**
- personaje_id **(FK)**
- medio_id **(FK)**


## Relaciones

1. Los **personajes** _poseen_ **armaduras** (_1 a M_)
1. Los **personajes** _pertenecen_ a un **signo** (_1 a M_)
1. Los **personajes** _pertenecen_ a un **pais** (_1 a M_)
1. Los **personajes** _tienen_ a un lugar de **entrenamiento** (_1 a M_)
1. Los **personajes** fueron _entrenados_ por un **maestro** (_1 a M_)
1. Los **personajes** _pertenecen_ a un **ejercito** (_1 a M_)
1. Los **personajes** _tienen_ un **rango** (_1 a M_)
1. Las **armaduras** _pertenecen_ a un **tipo** (_1 a M_)
1. Las **armaduras** _poseen_ una **version** (_1 a M_)
1. Las **armaduras** _pertenecen_ a un **tipo** (_1 a M_)
1. Los **personajes** _cuentan_ con **tecnicas** (_N a M_)
1. Los **franquicias** _pertenecen_ a **personajes** (_N a M_)
1. Los **medios** _tienen_ **personajes** (_N a M_)


### Reglas de Negocio

### personajes

1. Crear un personaje.
1. Leer todos los personajes.
1. Leer un personaje en particular.
1. Actualizar un personaje.
1. Eliminar un personaje.

### armaduras

1. Crear una armadura.
1. Leer todas las armaduras.
1. Leer una armadura en particular.
1. Actualizar una armadura.
1. Eliminar una armadura.

### armaduras_tipos

1. Crear una armadura_tipo.
1. Leer todas las armaduras_tipos.
1. Leer una armadura_tipo en particular.
1. Actualizar una armadura_tipo.
1. Eliminar una armadura_tipo.

### armaduras_versiones

1. Crear una armadura_version.
1. Leer todas las armaduras_versiones.
1. Leer una armadura_version en particular.
1. Actualizar una armadura_version.
1. Eliminar una armadura_version.

### signos

1. Crear un signo.
1. Leer todos los signos.
1. Leer un signo en particular.
1. Actualizar un signo.
1. Eliminar un signo.

### paises

1. Crear un país.
1. Leer todos los países.
1. Leer un país en particular.
1. Actualizar un país.
1. Eliminar un país.

### ejercitos

1. Crear un ejercito.
1. Leer todos los ejercitos.
1. Leer un ejercito en particular.
1. Actualizar un ejercito.
1. Eliminar un ejercito.

### rangos

1. Crear un rango.
1. Leer todos los rangos.
1. Leer un rango en particular.
1. Actualizar un rango.
1. Eliminar un rango.

### tecnicas

1. Crear una técnica.
1. Leer todas las técnicas.
1. Leer una técnica en particular.
1. Actualizar una técnica.
1. Eliminar una técnica.

### tecnicas_x_personajes

1. Crear un txp.
1. Leer las técnicas de un personaje.
1. Eliminar un txp.

### franquicias

1. Crear una franquicia.
1. Leer todas las franquicias.
1. Leer una franquicia en particular.
1. Actualizar una franquicia.
1. Eliminar una franquicia.

### franquicias_x_personajes

1. Crear un fxp.
1. Leer las franquicias de un personaje.
1. Eliminar un fxp.

### medios

1. Crear un medio.
1. Leer todos los medios.
1. Leer un medio en particular.
1. Actualizar un medio.
1. Eliminar un medio.

### medios_x_personajes

1. Crear un mxp.
1. Leer los medios de un personaje.
1. Eliminar un mxp.



