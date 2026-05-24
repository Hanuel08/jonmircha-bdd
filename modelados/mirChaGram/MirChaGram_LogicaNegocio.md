# MirChaGram

## Listado de Entidades

### post **(ED)**

- post_id **(PK)**
- post_date
- plot
- photo
- user_id **(FK)**

### user **(ED)**

- user_id **(PK)**
- user_date
- user_name
- email **(UQ)**
- password
- phone **(UQ)**
- bio
- web
- avatar
- birthdate
- genre
- country **(FK)**

### comment **(ED | EP)**

- comment_id **(PK)**
- comment_date
- comment
- post_id **(FK)**
- user_id **(FK)**

### heart **(ED | EP)**

- heart_id **(PK)**
- heart_date
- post_id **(FK)**
- user_id **(FK)**

### follow **(ED)**

- follow_id **(PK)**
- follow_date
- follow_user **(FK)**
- following_user **(FK)**

### country **(EC)**

- country_id **(PK)**
- country_name 


## Relaciones

Los **users** _publican_ **posts** (_1 a M_)
Los **user** _tienen_ un **country** (_1 a M_)
Los **users** _escriben_ **comments** (_1 a M_)
Los **post** _tienen_ **comments** (_1 a M_)
Los **users** _otorgan_ **hearts** (_1 a 1_)
Los **posts** _tienen_ **hearts** (_1 a M_)
Los **users** _tienen_ **follows** (_1 a M_)
Los **users** _siguen_ **follows** (_1 a M_)


## Reglas de Negocio

### post 

1. Crear un post
1. Leer un post en particular
1. Leer todos los posts
1. Leer todos los posts de un user
1. Actualizar el plot de un user
1. Eliminar un post

### user

1. Crear un user
1. Leer un user en particular
1. Leer todos los users
1. Validar un user
1. Actualizar datos de un user
1. Actualizar password de un user
1. Eliminar un user

### commnet

1. Crear un comment
1. Leer un comment en particular
1. Leer todos los comments de un post
1. Contar el numero de comments de un post
1. Eliminar un comment


- No tiene sentido actualizar las entidades pivote

### heart

1. Crear un heart
1. Contar el numero de hearts de un post
1. Eliminar un heart

### follow

1. Crear un follow
1. Contar el numero de followers de un user
1. Contar el numero de followings de un user
1. Eliminar el follow de un user

### country

1. Crear un pais
1. Leer un pais en particular
1. Leer todos los paises
1. Actualizar un pais
1. Eliminar un pais



