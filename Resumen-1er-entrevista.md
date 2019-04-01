# Entrevista a Osvaldo Mantecovich, dueño de Home Switch Home

### Resumen general de la empresa cliente:
Es una empresa que se encarga de una suerte de alquileres entre todos sus abonados para sus diferentes residencias a lo largo del país, utilizan un sistema propio para ocupar las mismas y actualmente se hace todo de forma manual en sus oficinas situadas en varios lugares del país, con empleados propios.

### Descripción general del software solicitado:
Se pide un software capaz de hacerse cargo del proceso de alquiler de residencias temporalmente, utilizando un sistema adaptado a las reglas de negocio impuestas por la empresa, de administrar nuevos abonados, manejo de promociones (hot sales), diferentes tipos de usuario incluyendo aquellos de tipo administrador, y también manejo de residencias. Manejo de pago de mensualidades y de créditos que se utilizan para realizar alquileres y también el catálogo principal por el cual navegan los usuarios para ver y/o reservar residencias de la empresa.

### Características del software:
Catálogo:
Contiene las residencias que se pueden adquirir con una o más fotos de las mismas
Datos que debe tener cada residencia:
* Nombre
* Ubicación
* Descripción
* Precio
* Foto/s
* Código

### Usuarios:
Tipos de usuario:
* Sin registrar
* Abonado 
* Abonado Premium
* Empleado
* Administrador


### Permisos por usuario:

* Ver catálogo: Usuario s/registar, Abonado, Abonado Premium, Empleado, Administrador.
* Contactar con página: Usuario s/registar, Abonado, Abonado Premium, Empleado, Administrador.
* Adquirir residencia para semana en los próximos 6 meses: Abonado, Abonado Premium, Empleado, Administrador.
* Participar en subastas y hot sales: Abonado, Abonado Premium, Empleado, Administrador.
* Adquirir residencia para semana en los próximos 12 meses: Abonado Premium, Empleado, Administrador.
* Comenzar Hot sales: Empleado, Administrador.
* Crear usuarios tipo empleado: Administrador.
* Agregar residencia nueva: Empleado, Administrador.

### Datos requeridos para ser Usuario de tipo Abonado: 
* Nombre y Apellido
* Correo electrónico
* Edad/Fecha de Nacimiento: Debe ser MAYOR de 18 años.
* Tarjeta de crédito

### Residencias:
se deben almacenar:
* Nombre
* Ubicación
* Descripción
* Precio por semana
* Foto/s
* Código
* Monto mínimo de subasta

### Adquisición de residencias:
Para semanas que ocurren dentro de un año a 6 meses a partir del momento actual:
* Los usuarios abonados premium pueden pagar la tarifa dispuesta en el catálogo para reservarlas sin necesidad de someter la residencia a subasta
* A los 6 meses la residencia entra en subasta por 3 días
se establece un monto mínimo de subasta
* Usuarios abonados y premium pueden participar
Si la residencia no posee ninguna puja, entra en el ciclo final de los 6 meses que quedan:
*Cualquier usuario abonado puede adquirir la residencia
*La residencia ahora es elegible para un Hot Sale 
Todas las adquisiciones hasta ahora consumen 1 crédito

### Hot Sales:
* Las residencias elegibles (no pujadas en subasta) pueden entrar en Hot Sale si un Admin o Empleado lo habilita manualmente
* No consumen créditos
* Ambos premium y abonados pueden adquirir residencias en hot sale

### Créditos:
* Son consumidos al adquirir una residencia si no está en Hot Sale
* Se dan 2 por año (se dan 2 a premium y abonados por igual?)
* El “año” comienza desde la fecha de registro del usuario


### Otros datos: 
* Las semanas son de Lunes a Domingo
