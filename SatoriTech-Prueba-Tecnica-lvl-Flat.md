![SatoriTech](https://github.com/marionsatoritech/PruebaTecnica/blob/main/Logotipo-satoritech2022%20(2).png) 

# Prueba Tecnica Flat
* HTML
* SCSS - LESS
* JS
* Vue JS 
> Router, Vuetify, VuexRouter, Vuetify, Vuex
* Laravel
> Migrations, DataBases, Seeders, Controllers, Jobs, WebHooks, Notifications, Providers, API, Services, LOG's

## Bienvenido a SatoriTech
Con objeto de evaluar tus conocimientos de tecnología, patrones de implementación y buenas prácticas te proponemos realizar una prueba de programación que nos ayudará a valorar tu candidatura.
En las siguientes secciones te exponemos los requisitos, así como las condiciones de implementación.

Recuerda que lo importante es la aplicacion de conocimientos no lo es tanto el termino de la prueba.

Arquitectura

* Base de datos
  * MySQL
* Backend
  * PHP - Laravel
  * MVC
  * API
* Frontend
  * JavaScript - VueJs
  * EcmaScript
  * SPA

## Funcionalidades

Se requiere realizar un ecommerce el cual cuente con dos apartados globales la tienda online, admin, dentro del apartado admin se deberan tener las opciones correspondientes (CRUD) para poder gestionar los productos, ingresos, categorias, ventas, proveedores, clientes y usuarios, por el apartado de tienda online deberemos contar con una pagina principal donde se muestre el listados de productos existentes, el detalle de cada producto asi como su calificacion, inicio de sesion del usuario y perfil, y carrito de compras.

## Desarrollo

* REGLAS DE NEGOCIO BASICAS 

1. Productos
  * Un producto es constituido por: SKU, NOMBRE, STOCK, IMAGEN, CALIFICAION
  * Un producto puede tener una categoria asignada
  * Un producto puede tener muchos ingresos
  * Un producto puede estar presente en muchas ventas
2. Categorias
   * Una categoria es constituida por: ID, NOMBRE, DESCRIPCION
   * Una categoria puede tener muchos productos asignados
3. Venta
   * Una venta es constituida por: ID, FOLIO, FECHA, IMPUESTO, TOTAL
   * Una venta puede tener muchos productos
   * Una venta puede tener un cliente
4. Ingresos
   * Un ingreso es constituida por: ID, FOLIO, FECHA, TOTAL MONETARIO, TOTAL CANTIDAD, TOTAL UNITARIO o X PRODUCTO
   * Un ingreso debe tener muchos productos
   * Un ingreso debe tener un proveedor
   * Un ingreso debe tener un usuario 
5. Proveedores
   * Un proveedor es constituido por: ID, NOMBRE, TELEFONO
   * Un proveedor puede estar presente en muchos ingresos
6. Clientes
  * Un cliente es constituido por: ID, NOMBRE, TELEFONO, CONTRASEÑA
  * Un cliente puede estar presente en muchas ventas
7. Usuarios
  * Un usuario es constituido por: ID, NOMBRE, TELEFONO, CONTRASEÑA
  * Un usuario puede estar presente en un ingreso

* GENERALES
- Todos los campos de las tablas son requeridos

* Detallados
- El Stock minimo para venta es 1 U
- En caso de no tener stock de algun producto se debe notificar a los usuarios
