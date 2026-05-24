# Sistema de Autenticacion

## Listado de entidades 

### usuario **(ED)**

- usuario_id **(PK)**
- username **(UQ)**
- password
- email **(UQ)**
- nombre
- apellido
- avatar
- activo
- fecha_creacion
- fecha_actualizacion


### rol **(EC)**

- rol_id **(PK)**
- nombre
- descripcion


### permiso **(EC)**

- permiso_id **(PK)**
- nombre
- descripcion


### rol_x_usuario **(EP)**

- rxu_id **(PK)**
- usuario_id **(FK)**
- rol_id **(FK)**


### permiso_x_rol **(EP)**

- pxr_id **(PK)**
- rol_id **(FK)**
- permiso_id **(FK)**



## Relaciones

1. **usuarios** _tienen_ **roles** (_N a M_).
1. **roles** _tienen_ **permisos** (_N a M_).


## Reglas de Negocio

### usuario

1. Crear un usuario
1. Leer un usuario en particular
1. Leer todos los usuarios
1. Actualizar un usuario
1. Validar un usuario
1. Habilitar un usuario
1. Inhabilitar el usuario
1. Actualizar datos de un usuario
1. Actualizar password de un usuario
1. Eliminar un usuario

### rol

1. Crear un rol
1. Leer un rol en particular
1. Leer todos los roles
1. Actualizar un rol
1. Eliminar un rol

### permisos

1. Crear un permiso
1. Leer un permiso en particular
1. Leer todos los permisos
1. Actualizar un permiso
1. Eliminar un permiso


- No tiene sentido actualizar las entidades pivote

### rol_x_usuario

1. Crear un rxu
1. Leer un rxu en particular
1. Leer todos los rxu
1. Leer todos los rxu de un usuario
1. Eliminar un rxu

### permiso_x_rol

1. Crear un pxr
1. Leer un pxr en particular
1. Leer todos los pxr
1. Leer todos los pxr de un rol
1. Eliminar un pxr


