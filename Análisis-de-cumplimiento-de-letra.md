# Objetivo:
Construir una solución fullstack compuesta de dos módulos (backend y frontend) a partir del requerimiento funcional descripto a continuación. 

# Requerimiento:
Se pide realizar un sitio web que permita personalizar muñecos de peluche antes de ser comprados. 

## 1. Existirán dos tipos de endpoints públicos (aquellos a los cuales el usuario podrá acceder sin necesidad de autenticarse) y privados.
### Endpoints públicos

- Lista de peluches
```
curl --location 'http://localhost:8080/toy/list'
```

- Lista de accesorios
```
curl --location 'http://localhost:8080/accessory/list'
```

- Lista de colores
```
curl --location 'http://localhost:8080/color/list'
```

- Registro nuevo de usuario
```
curl --location 'http://localhost:8080/user/register' \
--header 'Content-Type: application/json' \
--data-raw '{
  "email": "xp7N5UMolv@hotmail.com",
  "password": "xp7N5UMolv"
}'
```

- Ranking de peluches
```
curl --location 'http://localhost:8080/user-toy/ranking'
```

### Endpoints privados

- Confirmación de email

Este endpoint no maneja autenticación, sin embargo es considerado como privado debido a que para acceder al código de verificación se debe acceder al mail de usuario y eventualmente acceder al link de confirmación. Además, el código de confirmación consta de dos pasos, comprobar que el mismo existe en la caché y además coincida con código de confirmación guardado en base de datos para el usuario.
```
curl --location 'http://localhost:8080/user/confirm-email/7658f9d5-1039-4821-9408-76ca12c6f6a2'
```

- Autenticación o Login
```
curl --location 'http://localhost:8080/auth/login' \
--header 'Content-Type: application/json' \
--data-raw '{
  "email": "xp7N5UMolv@hotmail.com",
  "password": "xp7N5UMolv"
}'
```

- Crear peluche para un usuario específico

El usuario para el cual crear el peluche se determina a través del token de autenticación que se envía a través del `header` de autorización.
```
curl --location 'http://localhost:8080/user-toy/create' \
--header 'Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjoiNjYyMDRmOTc2YjA4ZmI3MTI4YzczNzIyIiwiaWF0IjoxNzEzMzkzNTYwLCJleHAiOjE3MTMzOTcxNjB9.AsWD533qX27vCjCvD5aykfXhhY7eRNes4QnLvTJHu8w' \
--header 'Content-Type: application/json' \
--data '{
  "toy": "perro",
  "color": "verde",
  "accessory": "camiseta y pelota de fútbol"
}'
```

- Acceso a la lista de peluches de un usuario determinado
```
curl --location 'http://localhost:8080/user-toy/list' \
--header 'Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjoiNjYyMDRmOTc2YjA4ZmI3MTI4YzczNzIyIiwiaWF0IjoxNzEzMzkzNTYwLCJleHAiOjE3MTMzOTcxNjB9.AsWD533qX27vCjCvD5aykfXhhY7eRNes4QnLvTJHu8w'
```

## 2. El usuario debe poder logearse a la aplicación con usuario (email) y contraseña.

El login se realiza a través del siguiente endpoint:
```
curl --location 'http://localhost:8080/auth/login' \
--header 'Content-Type: application/json' \
--data-raw '{
  "email": "xp7N5UMolv@hotmail.com",
  "password": "xp7N5UMolv"
}'
```

La respuesta de este endpoint puede dar como resultado los siguientes `status_code`:
- `200`: El usuario se ha brindado un email y una contraseña correcta, la respuesta además incluye un token del tipo JWT, que le servirá para autorizar el acceso a otros endpoints que lo requieran.
- `401`: NO AUTORIZADO - El usuario no ha brindado un email o contraseña correctas, o bien el email del usuario no ha sido verificado.

## 3. El usuario podrá seleccionar de un conjunto de opciones el peluche de su gusto y personalizarlo

> Opciones disponibles (las opciones deben visualizarse a partir de una imagen)
> - perro
> - conejo
> - oso
> - mapache
> - gato
>
> Color:
> - rosa
> - amarillo
> -verde
>
> Accesorios:
> - camiseta y pelota de futbol
> - guitarra eléctrica
> - notebook

Al iniciar la aplicación por primera vez se ejecuta un inicializado de base de datos con valores por defecto. El mismo puede encontrarse en la siguiente ruta: `./src/infrastructure/MongoDB.js`

Allí se encuentra el método `initialize` que se encarga de crear en base de datos los objetos solicitados por la letra. En caso de que ya existan estos objetos en base de datos no se realiza ninguna acción.

## 4. Al finalizar la personalización el usuario podrá ver un resumen que describa su elección y aceptar para que se guarde la configuración.

En esta primera entrega lo considero un punto donde la responsabilidad estaría, eventualmente, en el frontend. No guardando el estado de la configuración en transición en el backend. Por tal motivo no incluyo un endpoint para guardar este estado en transición.

## 5. Un usuario podrá tener más de un muñeco personalizado.
La relación entre usuario (esquema: `User`) y muñeco (combinación de esquemas: `Toy`, `Color` y `Accessory`) es de uno a muchos a través del esquema `UserToy` y del propio esquema `User` con su nodo `Toys` de tipo colección.

Todos los modelos de los esquemas de la base de datos se pueden encontrar en la siguiente ruta: `./src/domain/models`.

## 6. Generar un ranking público que muestre los 3 muñecos más elegidos para personalizar, mostrando la cantidad de veces que se ha elegido.

Se podrá acceder al ranking público a través del siguiente endpoint:
```
curl --location 'http://localhost:8080/user-toy/ranking'
```

El tamaño de página está determinado por la variable de entorno: `PAGE_SIZE`.

La consulta utilizada para acceder al ranking es la siguiente:
```
return await UserToyModel.aggregate()
  .group({
    _id: {
      toy: '$toy',
      color: '$color',
      accessory: '$accessory',
    },
    total: { $sum: '$quantity' },
  })
  .sort({ total: -1 })
  .limit(limit)
  .skip(limit * (page - 1))
  .exec();
};
```


## 7. El usuario podrá eliminar el muñeco que personalizó en caso de no quererlo más.
