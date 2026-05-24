# PeliSeries

## Listado de Entidades

### pelicula **(ED)**

- pelicula_id **(PK)**
- titulo
- estreno
- duracion
- sinopsis
- estudio
- director
- elenco
- poster
- trailer
- pais **(FK)**

### serie **(ED)**

- serie_id **(PK)**
- titulo
- estreno
- final
- sinopsis
- estudio
- creador
- elenco
- poster
- trailer
- pais **(FK)**

### temporada **(ED)**

- temporada_id **(PK)**
- serie_id **(FK)**
- numero
- estreno
- titulo
- sinopsis
- poster
- trailer

### episodio **(ED)**

- episodio_id **(PK)**
- temporada_id **(FK)**
- numero
- estreno
- titulo
- sinopsis
- director
- duracion

### pais **(EC)**

- pais_id **(PK)**
- nombre

### genero **(EC)**

- genero_id **(PK)**
- nombre

### genero_x_pelicula **(EP)**

- gxp_id (PK)
- pelicula_id (FK)
- genero_id (FK)

### genero_x_serie **(EP)**

- gxs_id (PK)
- serie_id (FK)
- genero_id (FK)


## Relaciones

1. Las **peliculas** _pertenecen_ a un **pais** (_1 a M_)
1. Las **series** _pertenecen_ a un **pais** (_1 a M_)
1. Una **temporada** _tiene_ una **serie** (_1 a M_)
1. Una **temporada** _tiene_ **episodios** (_1 a M_)
1. Un **genero** _contiene_ **peliculas** (_N a M_)
1. Un **genero** _contiene_ **series** (_N a M_)


## Reglas de Negocio

### pelicula 

1. Crear una pelicula
1. Leer todas las peliculas
1. Leer una pelicula en particular
1. Actualizar una pelicula
1. Eliminar una pelicula

### serie

1. Crear una serie
1. Leer todas las series
1. Leer una serie en particular 
1. Actualizar una serie
1. Eliminar una serie
1. Leer todos las temporadas de una serie
1. Leer todos los episodios de una serie

### temporada

1. Crear una temporada
1. Leer todas las temporadas de una serie
1. Leer una temporada de una serie en particular
1. Leer los episodios de una temporada
1. Actualizar una temporada
1. Eliminar una temporada

### pais 

1. Crear un pais
1. Leer todos los paises
1. Leer un pais en particular
1. Actualizar un pais
1. Eliminar un pais

### genero

1. Crear un genero
1. Leer todos los generos
1. Leer un genero en particular
1. Leer todas las peliculas de un genero
1. Leer todas las series de un genero
1. Actualizar un genero
1. Eliminar un genero

### genero_x_pelicula

1. Crear un gxp
1. Leer todos los generos a los que pertenece una pelicula
1. Eliminar un gxp

### genero_x_serie

1. Crear un gxs
1. Leer todos los generos a los que pertenece una serie
1. Eliminar un gxs


