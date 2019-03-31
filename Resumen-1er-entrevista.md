# Entrevista a Osvaldo Mantecovich, dueño de Home Switch Home

## Resumen general de la empresa cliente:
### Resumen general de la empresa cliente:

Es una empresa que se encarga de una suerte de alquileres entre todos sus abonados para sus diferentes propiedades a lo largo del país, utilizan un sistema propio para ocupar las mismas y actualmente se hace todo de forma manual en sus oficinas situadas en varios lugares del país, con empleados propios.

Descripción general del software solicitado:
Se pide un software capaz de hacerse cargo del proceso de alquiler de propiedades temporalmente, utilizando un sistema adaptado a las reglas de negocio impuestas por la empresa, de administrar nuevos abonados, manejo de promociones (hot sales), diferentes tipos de usuario incluyendo aquellos de tipo administrador, y también manejo de propiedades. Manejo de pago de mensualidades y de créditos que se utilizan para realizar alquileres y también el catálogo principal por el cual navegan los usuarios para ver y/o reservar residencias de la empresa.

Características del software:
Catálogo:
Contiene las residencias que se pueden adquirir con una o más fotos de las mismas
Datos que debe tener cada residencia:
nombre
ubicación
descripción
precio
foto/s
código
Preguntas pendientes:
Que pasa si le damos click a una propiedad? cómo sería esa pantalla?
en donde se muestran las semanas disponibles de cada propiedad?
Qué forma va a tener el catálogo? filtros? por qué parametros se puede filtrar?

Header?:
Va a haber un header común a todas las paginas de donde el usuario pueda acceder a su perfil? donde va a estar el logo de la página?

Footer?:
Va a haber un footer con la información para contactar a la empresa y cualquier aviso legal que haga falta? qué información tenemos que mostrar?

Usuarios:
Tipos de usuario:
Sin registrar
Abonado 
Abonado Premium
Empleado
Administrador

Donde va a estar situado el login de los usuarios?
Qué acciones puede realizar un usuario con respecto a su perfil? página de mi perfil?
Calendario de pago, correos con comprobantes de pago mensual? historial de pagos y/o histórico de reservas anteriores y/o futuras?

Permisos por usuario:

### El cuadro no se ve bien, reimplementar

Ver catálogo
Contactar con página
Adquirir propiedad para semana en los próximos 6 meses
Participar en subastas y hot sales
Adquirir propiedad para semana en los próximos 12 meses
Comenzar Hot sales
Crear usuarios tipo empleado
Agregar residencia nueva
Usuario s/registrar
x
x












Abonado
x
x
x
x








Abonado Premium
x
x
x
x
x






Empleado
x
x
?
?
?
x


?
Administrador
x
x
x
x
x
x
x
x

Datos requeridos para ser Usuario de tipo Abonado: 
    -    Nombre y Apellido
    -    Correo electrónico
    -    Edad/Fecha de Nacimiento: Debe ser MAYOR de 18 años.
    -    Tarjeta de crédito

(El cliente dió a entender que los Empleados/Admin solo requieren nombre, apellido y correo electrónico)



Propiedades:
se deben almacenar:
nombre
ubicación
descripción
precio por semana
foto/s
código
monto mínimo de subasta
Histórico de usos por clientes y/o propiedad?

Adquisición de propiedades:
Para semanas que ocurren dentro de un año a 6 meses a partir del momento actual:
Los usuarios abonados premium pueden pagar la tarifa dispuesta en el catálogo para reservarlas sin necesidad de someter la propiedad a subasta
A los 6 meses la propiedad entra en subasta por 3 días
se establece un monto mínimo de subasta
monto máximo o buyout?
usuarios abonados y premium pueden participar
Si la propiedad no posee ninguna puja, entra en el ciclo final de los 6 meses que quedan
cualquier usuario abonado puede adquirir la propiedad
La propiedad ahora es elegible para un Hot Sale 
Todas las adquisiciones hasta ahora consumen 1 crédito

Hot Sales:
Las propiedades elegibles (no pujadas en subasta) pueden entrar en Hot Sale si un Admin o Empleado lo habilita manualmente
tienen un precio prefijado por el empleado?
no consumen créditos
ambos premium y abonados pueden adquirir propiedades en hot sale
tienen una duración fijada por el empleado?

Créditos:
Son consumidos al adquirir una propiedad si no está en Hot Sale
Se dan 2 por año (se dan 2 a premium y abonados por igual?)
el “año” comienza desde la fecha de registro del usuario
se pueden comprar créditos?


Otros datos: 
    -    Las semanas son de Lunes a Domingo
