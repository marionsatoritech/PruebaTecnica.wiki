![SatoriTech](https://github.com/marionsatoritech/PruebaTecnica/blob/main/Logotipo-satoritech2022%20(2).png) 

# Prueba Tecnica Flat
* HTML
* SCSS - LESS
* JS
* Vue JS 
> Router, Vuetify, VueRouter, Vuetify, Vuex
* Laravel
> Migrations, DataBases, Seeders, Controllers, Jobs, WebHooks, Notifications, Providers, API, Services, LOG's, Laravel Excel

## Bienvenido a SatoriTech
Con objeto de evaluar tus conocimientos de tecnología, patrones de implementación y buenas prácticas te proponemos realizar una prueba de programación que nos ayudará a valorar tu candidatura.
En las siguientes secciones te exponemos los requisitos, así como las condiciones de implementación.

Recuerda que lo importante es la aplicacion de conocimientos no lo es tanto el termino de la prueba, sin embargo la prueba tiene un maximo de entrega de 2 semanas.

En todo momento deberas hacer uso del [ESTANDAR SATORI ](https://github.com/marionsatoritech/PruebaTecnica/blob/main/Estandares_Satori.pdf)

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

Se requiere realizar un ecommerce el cual cuente con dos apartados globales la tienda online, admin, dentro del apartado admin se deberan tener las opciones correspondientes (CRUD) para poder gestionar los productos, ingresos, categorias, ventas, proveedores, clientes y usuarios, por el apartado de tienda online deberemos contar con una pagina principal donde se muestre el listados de productos existentes, el detalle de cada producto, inicio de sesion del usuario y perfil, y carrito de compras.

## Desarrollo

### REGLAS DE NEGOCIO BASICAS 

> NOTA: Los siguiente son campos basicos, ademas de los descritos deben agregarse los campos necesarios para el manejo de pagos con STRIPE

1. Productos
   * Un producto es constituido por: SKU, NOMBRE, STOCK, IMAGEN, CALIFICACION
   * Un producto puede tener una categoria asignada
   * Un producto puede tener muchos ingresos
   * Un producto puede estar presente en muchas ventas
2. Categorias
   * Una categoria es constituida por: ID, NOMBRE, DESCRIPCION
   * Una categoria puede tener muchos productos asignados
3. Venta
   * Una venta es constituida por: ID, FOLIO, FECHA, IMPUESTO, TOTAL, ESTADO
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
  * Un cliente es constituido por: ID, NOMBRE, TELEFONO, EMAIL ,CONTRASEÑA
  * Un cliente puede estar presente en muchas ventas
7. Usuarios
  * Un usuario es constituido por: ID, NOMBRE, TELEFONO, CONTRASEÑA
  * Un usuario puede estar presente en un ingreso

### GENERALES

- Todos los campos de las tablas son requeridos
- Todos los campos de nombre y descripcion tendran una longitud maxima de 150 caracateres
- Las contraseñas deben ser minimo 8 maximo 16 
- El Stock minimo para venta es 1 U
- En caso de no tener stock de algun producto se debe notificar a los usuarios por notificacion interna del ecommerce
- Para los campos de telefono y correo se deben realizar validaciones correspondientes a longitud y formatos
- El TOTAL CANTIDAD minimo para un ingreso es de 1
- Debe existir un cliente logeado para realizar la venta
- Una venta puede tener N cantidad de un solo producto al igual que un ingreso
- El inpuesto por defecto es del 16% sobre la venta
- Se debe enviar un recibo al cleinte despues de realizar la compra
- Debe existir un proceso que genere un reporte de ventas en excel (Productos vendidios, cantidad x producto, total vendido al final del dia) este debe ser generado a la 11:00 PM UTC y enviado a todos los usuarios
- Los clientes pueden tener acceso unicamente a la tienda oline y los apartados correcpondientes
- Los usuarios puede tener acceso al administrador y sus cruds
- En caso de que un usuario edite una venta debe registrarse en LOG fecha y hora de la modificacion, campo modificado, valor anterior y valor nuevo
- Debe exisitir un LOG donde se registren todas las ventas, folio de la venta, monto final, id del cliente
- Se debe hacer uso de STRIPE SDK para procesar los pagos
- El estado del pago debe ser actualizado atraves del webHook de Stripe (Necesario usar listener)
- Hacer uso de Validaciones en Request y al menos dos capas de validacion (Validaciones front, back)

## Entregable

Subir a GIT el repositorio del proyecto tomando en cuenta que cada caracteristica es un commit dentro del repositorio