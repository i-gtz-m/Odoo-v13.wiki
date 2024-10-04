# Glosario de Términos

Este glosario describe los términos y conceptos utilizados en el código y la documentación relacionada con la remoción de reservas de las órdenes de venta en las compañías 'INGENIERIA Y PRODUCTOS DE ACERO' y 'FORTALEZA DE ACERO, TUBOS Y MALLAS'.

## A

### Acción Planificada
- Tarea o proceso automático programado para ejecutarse en intervalos específicos en Odoo. En este contexto, se refiere a la acción que realiza la remoción de reservas de productos.

## C

### Campo `special_comments`
- Un campo en el modelo `sale.order` utilizado para almacenar comentarios especiales relacionados con una orden de venta. Es clave para definir si una orden de venta debe ser excluida de la remoción de reservas con base en las palabras clave "NNP" y "NQR".

### Campo `parent_code`
- Campo en el modelo `sale.order` de la compañía 'FORTALEZA DE ACERO, TUBOS Y MALLAS' (OVM) que guarda la referencia al nombre de la orden de venta relacionada en 'INGENIERIA Y PRODUCTOS DE ACERO' (OVC).

## D

### `do_unreserve()`
- Método del modelo `stock.picking` que se utiliza para anular las reservas de productos en los movimientos de inventario relacionados con una orden de venta.

## L

### Límite (`limit`)
- Parámetro utilizado en búsquedas en Odoo para restringir el número de registros que se recuperan. En este código, se usa para limitar la búsqueda de órdenes de venta a un máximo de 200 (o 5 durante la prueba).

## N

### "NNP" (No Quitar Ni Poner Reservas)
- Una cadena que, si está presente en el campo `special_comments` de una orden de venta (OVC u OVM), indica que no se deben modificar las reservas de esa orden. 

### "NQR"
- Cadena utilizada en el campo `special_comments` para indicar que una orden de venta debe ser excluida de la remoción de reservas.

## O

### Orden de Venta de INGENIERIA (OVC)
- Las órdenes de venta (`sale.order`) que pertenecen a la compañía 'INGENIERIA Y PRODUCTOS DE ACERO'. En el proceso, se verifica si estas órdenes deben ser procesadas para la remoción de reservas.

### Orden de Venta de FORTALEZA (OVM)
- Las órdenes de venta (`sale.order`) que pertenecen a la compañía 'FORTALEZA DE ACERO, TUBOS Y MALLAS'. Estas órdenes están relacionadas con las OVC y también se verifican antes de realizar la remoción de reservas.

## R

### Remoción de Reservas
- Proceso por el cual se anulan las reservas de productos en los movimientos de inventario asociados a una orden de venta. En este código, se realiza mediante el método `do_unreserve()`.

## S

### `stock.picking`
- Modelo en Odoo que representa los movimientos de inventario. En este contexto, se utiliza para buscar y anular las reservas de productos relacionadas con las órdenes de venta (OVM).

## V

### Vista de Formulario
- Tipo de vista en Odoo que muestra los detalles de un registro específico (como una orden de venta). En el proceso de agregar un botón en Odoo Studio, la vista de formulario es donde se coloca el botón para acceder a la documentación.

