# TechStore: fabricación y punto de venta en Odoo

**Autor:** José Miguel Gutiérrez López · 2.º DAM · Sistemas de Gestión Empresarial · Tema 8

**Empresa:** TechStore - Gutiérrez.

Las capturas obligatorias del enunciado están marcadas como **Captura obligatoria 1 a 6**. El resto son capturas de apoyo que he añadido para que se vea el proceso completo.

---

## Antes de empezar: apps instaladas

Para empezar he instalado las apps de Punto de venta, Inventario, Fabricación y Facturación.

![Apps instaladas](capturas/01-apps-instaladas.png)

---

## Parte A · Punto de venta

### Productos importados en el PdV · Captura obligatoria 1

Después, importé los 5 productos con el archivo .csv. La primera vez las tildes me salían mal porque Odoo leyó el archivo con otra codificación, entonces lo que hice fue borrarlos y los volví a importar con UTF-8.

![Productos importados en el PdV](capturas/02-productos-importados.png)

### Apertura de la caja con 100 €

Luego, al abrir la sesión puse 100 € como efectivo de apertura, que es el dinero que hay en la caja para dar cambio.

![Apertura de caja con 100 €](capturas/03-apertura-caja.png)

### Productos disponibles en la caja

Aquí se ve como los 5 productos salen en la pantalla de la caja, lo que quiere decir que están disponibles para vender en el PdV.

![Productos en la caja](capturas/04-productos-en-caja.png)

### Ticket de la venta

Luego, vendí 2 ratones inalámbricos y 1 teclado mecánico en efectivo.

![Ticket de la venta](capturas/05-ticket-venta.png)

### Ticket de la devolución · Captura obligatoria 2

Aquí se ve como el cliente devolvió 1 ratón. Lo hice desde la pantalla de la caja del PdV, y el ratón sale con cantidad −1 y se le devuelven 24,08 € en efectivo.

![Ticket de la devolución](capturas/06-ticket-devolucion.png)

### Recuento del cierre

Al cerrar la caja, se calcula el efectivo que debería haber: 100 € de apertura más 84,46 € de la venta menos la devolución, en total 184,46 €. Conté esa misma cantidad en la caja y la diferencia es 0, así que la caja cuadra.

![Recuento del cierre de caja](capturas/07-recuento-cierre.png)

### Sesión del PdV cerrada · Captura obligatoria 3

La sesión queda en estado Cerrado y registrado, con 100 € de saldo inicial, 184,46 € de saldo final y 2 pedidos: la venta y la devolución.

![Sesión del PdV cerrada](capturas/08-sesion-cerrada.png)

---

## Parte B · Fabricación

### Componentes creados con stock inicial 0

 Después, activé las órdenes de trabajo en los ajustes de Fabricación y creé los centros de trabajo Taller Hardware, a 25 €/h, y Taller Software, a 20 €/h. Después creé las 5 piezas y el PC Oficina siendo productos que tienen inventario. Cuanddo los cree tenían stock 0.

| Producto | Coste |
|---|---|
| Placa base | 95,00 € |
| CPU | 160,00 € |
| Módulo RAM 8 GB | 25,00 € |
| SSD 500 GB | 45,00 € |
| Caja ATX | 40,00 € |
| PC Oficina | Lo calcula Odoo. Precio de venta 599,00 € |

![Stock inicial de los componentes](capturas/09-stock-inicial.png)

### Lista de materiales del PC Oficina · Captura obligatoria 4

La lista de materiales es por lo que está formado el PC, que lleva 1 placa base, 1 CPU, 2 módulos RAM de 8 GB, 1 SSD de 500 GB y 1 caja ATX.

![Lista de materiales: componentes](capturas/10-ldm-componentes.png)

Luego, en la pestaña "Operaciones" se puede ver la ruta Montaje PC con sus dos operaciones, que son el Montaje hardware en el Taller Hardware que dura 30 minutos, y la Instalación software en el Taller Software que dura 15 minutos.

![Lista de materiales: ruta Montaje PC](capturas/11-ldm-ruta.png)

### Orden de producción sin stock de componentes

Después cuando confirmé la orden de 2 PC Oficina, los componentes salían como No disponible porque no había stock. Para arreglarlo puse 10 unidades de cada producto en el Inventario.

![Orden con componentes no disponibles](capturas/12-orden-sin-stock.png)

### Orden de producción en estado Hecho · Captura obligatoria 5

Ya luego con un stock suficiente, la orden que se creó, se hizo entera y se puso en Hecho. Se usaron en total 2 placas, 2 CPU, 4 módulos RAM, 2 SSD y 2 cajas.

![Orden de producción en estado Hecho](capturas/13-orden-hecho.png)

### Stock actualizado después de fabricar

Después de fabricar el stock cambia, y vemos que el PC Oficina tiene 2 unidades y que las piezas han bajado, ya que hay en stock 8 placas, 8 CPU, 6 módulos RAM, 8 SSD y 8 cajas.

![Stock actualizado](capturas/14-stock-actualizado.png)

---

## Parte C · Costes y preguntas

### Informe Estructura y costo · Captura obligatoria 6

En total el fabricar un PC Oficina cuesta 407,50 €, 390 € son de materiales y 17,50 € de mano de obra, que son 12,50 € del montaje y 5 € de la instalación del software.

![Informe Estructura y costo](capturas/15-estructura-y-costo.png)

### Preguntas

**a) ¿Por qué la devolución se hace en el frontend del PdV y no en el backend?**

Porque la hace el dependiente en la caja, que es quien atiende al cliente y le devuelve el dinero. Así la devolución entra en la misma sesión y al cerrar la caja cuadra.

**b) Si faltan componentes para fabricar, ¿qué módulos intervienen hasta tener el PC a la venta en la tienda?**

Primero Fabricación ve que faltan piezas al confirmar la orden y las repuse con un ajuste en Inventario. Luego Fabricación monta el PC, Inventario lo suma al stock y el Punto de venta lo vende en la tienda.

**c) ¿Qué aporta usar una ruta con centros de trabajo frente a fabricar sin ruta?**

La ruta dice los pasos, en qué taller se hace cada uno y cuánto tarda, así se puede organizar el trabajo y calcular la mano de obra. Sin ruta el PC costaría 390 € en vez de 407,50 €, porque faltarían los 17,50 € de mano de obra.
