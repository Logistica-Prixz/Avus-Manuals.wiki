
## Descripción
El registro de asistencia tiene la tarea de registrar las horas de entrada y salida de los repartidores en base a los horarios establecidos. El repartidor tiene que seleccionar la sucursal en la que desea hacer check-in, y debe estar físicamente en esta, y es posible validar esto gracias a que cuando se realiza check-in y check-out se almacena la ubicación actual del dispositivo.

## Visualización
![Daily schedules](https://res.cloudinary.com/prixz/image/upload/v1593720067/Manuales/Driver/check-in/Daily_Schedules.png)
[Imagen completa](https://res.cloudinary.com/prixz/image/upload/v1593720067/Manuales/Driver/check-in/Daily_Schedules.png)

Esta página se encarga de mostrar los repartidores que tienen asignado un horario para el día actual. Muestra su hora de entrada y salida, así como la hora que realizaron check-in, check-out, el tiempo de retraso y tiempo activos. Otro aspecto importante que se muestra en la tabla es la zona horaria, esta se obtiene mediante el estado de la dirección de la sucursal base que tiene asignado el repartidor. 

### Zonas horarias
México se divide en 4 zonas horarias.
* Tiempo del Sureste
* Tiempo del Centro
* Tiempo del Pacífico
* Tiempo del Noroeste

**Nota:** _Sonora tiene tiempo del pacifico pero este siempre es UTC-7, es decir no tiene cambios de horarios._

![Time zones](https://www.paratodomexico.com/imagenes/geografia-de-mexico/Mapa_Husos_Horarios_de_Mexico.png)

Para obtener la zona horaria del repartidor, se usa el estado en el que se encuentra la sucursal base que tiene asignada.

La página de Asistencia Diaria no se muestra la zona horaria como tiempo del sureste, tiempo del centro, etc., sino en un formato de `America/ciudad`, ejemplo, America/Cancún. 

Otra cosa importante a recalcar, es que en las zonas horarias no se presentan todas las ciudades, sino que solo se muestra una ciudad por zona horaria, es decir, si la sucursal base se encuentra en Chihuahua, la zona horaria no mostrará `America/Chihuahua` sino `America/Mazatlan`, esto porque la ciudad de Mazatlan y la ciudad de Chihuahua comparten la misma zona horaria. De igual manera si la sucursal se encuentra en Guadalajara, no mostrará `America/Guadalajara` sino `America/Mexico_City`, ya que ambas ciudades pertenecen a la misma zona horaria.

La zona horaria toma relevancia cuando el monitorista y el repartidor se encuentran en diferentes zonas horarias.

**Ejemplo**

* El monitorista se encuentra en la Ciudad de México y su hora actual son las 14:00 hrs.
* El repartidor se encuentra en la Ciudad de Chihuahua y su hora actual son las 13:00 hrs.
* El repartidor tiene un horario de 13:15 - 20:00 hrs.

En este caso parecería, para el monitorista, que el repartidor tiene un retardo, pues su hora de entrada son las 13:05 y la hora actual son las 14:00 hrs, pero en realidad el repartidor no tiene retardo aun porque en su hora actual son las 13:00

## Asignación
Otro cambio visual que se realizó fue en el menú de asignación. El cambio tiene la finalidad de mostrar los status de los repartidores.

**Status**

El repartidor se puede encontrar en tres status:
* El repartidor no ha realizado check-in.
* El repartidor ya realizó check-in.
* El repartidor ya realizó check-out, es decir, ya terminó su jornada

Los distintos status se representan con un ícono y un color específico como se muestra en la siguiente imagen. 

![Asignación](https://res.cloudinary.com/prixz/image/upload/v1593789628/Manuales/Driver/check-in/assignation.png)

## Errores en la aplicación

### Sin sucursal asignadas
El repartidor puede recibir el siguiente error en su aplicación:
![No-branches-error](https://res.cloudinary.com/prixz/image/upload/v1593649068/Manuales/Driver/check-in/no-branches.png)

Este error se debe a que el repartidor no tiene asignada ninguna sucursal como se muestra en la siguiente imagen: 
![No branches error form](https://res.cloudinary.com/prixz/image/upload/v1593719174/Manuales/Driver/check-in/no-branches-form.png)

La manera de solucionarlo es simplemente asignándole sucursales.
