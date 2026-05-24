# Carreras

## Listado de Entidades

**(PK)**: Primary Key
**(FK)**: Foreign Key
**(UQ)**: Unique Atrribute
**(ED)**: Entidad de datos
**(EC)**: Entidad de catalogo
**(EP)**: Entidad de pivote

### carreras **(ED)**

- carrera_id **(PK)**
- nombre
- tipo_de_carrera **(FK)**
- fecha
- tiempo
- mejor_tiempo
- altitud
- pais **(FK)**
- foto

### tipo_carreras **(EC)**

- tipo_carrera_id **(PK)**
- descripcion 
- distancia


### Paises **(EC)**

- pais_id **(PK)**
- nombre


## Relaciones

1. Una **carrera** _pertenece_ a un **tipo de carrera** (_1 a M_).
1. Una **carrera** se _corre_ en un **pais** (_1 a M_).


## Diagramas

### Modelo Relacional de la Base de Datos

* Las relaciones eran uno a muchos y no 1 a 1 - Error de diagrama
![Modelo Relacional de la BD](./carreras.drawio.png)

## Reglas de Negocio

### carreras

1. Crear el registro de una carrera
1. Leer el registro de una(s) carrera(s) dada una condicion en particular
1. Leer todos los registros de la entidad carreras
1. Actualizar los datos de una carrera
1. Eliminar los datos de una carrera dada una condicion en particular

### tipos_carreras

1. Todos los valores del atributo distancia deberian estar expresados en kilometros y no se podran repetir
1. Crear el registro de un tipo de carrera
1. Leer el registro de uno(s) tipo(s) de carrera(s) dada una condicion en particular
1. Leer todos los registros de la entidad tipos carreras
1. Actualizar los datos de un tipo de carrera
1. Eliminar los datos de un tipo de carrera dada una condicion en particular

### paises

1. Crear el registro de un país
1. Leer el registro de un(os) pais(es) dada una condición en particular.
1. Leer todos los registros de la entidad paises.
1. Actualizar los datos de un país dada una condición en particular.
1. Eliminar los datos de un páis dada una condición en particular.





## Notas

- Los nombre de entidades se hacen en plural y los atirubtos en singular