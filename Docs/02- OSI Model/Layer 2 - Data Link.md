**Concepto Clave**  
 La **capa 2 – Enlace de Datos** toma los **bits** de la capa física y los encapsula en **tramas**, permitiendo la **comunicación lógica** entre dispositivos dentro de una misma red. Se encarga de la **identificación mediante direcciones MAC**, **detección básica de errores**, **control de flujo** y de decidir **quién puede transmitir y cuándo**.

**Puntos clave para el examen Network+:**

* Los datos en capa 2 se llaman **tramas**.

* Usa **direcciones MAC** (**48 bits en hexadecimal**):

  * **Primeros 24 bits (OUI)**: identifican al **fabricante**.

  * **Últimos 24 bits**: identifican de forma **única** al dispositivo.

* La comunicación es **lógica**, no física (eso fue capa 1).

* Incluye **control de acceso al medio** (evita que todos transmitan a la vez).

* Proporciona **control de flujo básico** y **detección de errores** (checksum/paridad).

* Modos de comunicación en capa 2:

  * **Isócrono**: reloj común \+ franjas horarias fijas (baja sobrecarga).

  * **Síncrono**: reloj común \+ tramas de inicio y fin.

  * **Asíncrono**: relojes independientes \+ bits de inicio/parada.

* **Dispositivos de capa 2**:

  * **NIC (tarjeta de red)**

  * **Puentes (bridges)**

  * **Switches (conmutadores)**

* Los **switches** usan **direcciones MAC** y **tablas CAM** para enviar tramas **solo al puerto correcto**, a diferencia de los hubs.

**Analogía del mundo real**  
 La capa 2 es como un **moderador en una reunión**. No importa dónde estén sentadas las personas (físico), sino **quién habla, cuándo puede hablar y a quién va dirigido el mensaje**. Usa nombres (MAC) para identificar a cada persona y evita que todos hablen al mismo tiempo.

Transcripción Curso:Bienvenido a la capa dos del modelo OSI,  
la capa de enlace de datos.  
En la capa de enlace de datos,  
vamos a empaquetar los bits que obtuvimos de la capa uno y ponerlos  
en tramas, y luego vamos a tomar  
esas tramas y transmitirlas  
a través de la red mientras se realiza alguna detección  
de errores, corrección, identificación de dispositivos de  
red únicos utilizando direcciones MAC, y vamos a proporcionar algún  
control de flujo.  
Ahora bien, una dirección MAC es una dirección de control de acceso  
a medios, que es un medio para identificar físicamente un dispositivo  
y permitirle operar en una topología lógica.  
Así que cuando empezamos a hablar de topologías físicas  
en la última lección y la última capa, nos ocupamos  
de las cosas físicamente, pero ahora  
tenemos que tratar con las cosas en un nivel lógico.  
Estas direcciones MAC son increíblemente importantes  
para tratar con switches y otros dispositivos de capa dos.  
Cuando se trata de identificar direcciones  
MAC, cada fabricante de una tarjeta de  
red asigna un sistema de direccionamiento físico único de 48  
bits a cada tarjeta de interfaz de red que produce.  
Como puede ver aquí, tenemos números hexadecimales de 12 dígitos que  
se utilizan para representar estas direcciones MAC.  
Estas direcciones MAC siempre se escriben hexadecimalmente,  
donde cada una de las letras o números  
se considera cuatro bits.  
Los primeros 24 bits, o las 6 letras como puede ver aquí, identifican  
al vendedor concreto que fabricó esa tarjeta.  
En nuestro ejemplo, tenemos D2:51:F1, y esto va a identificar  
de forma única a la persona  
que hizo esta tarjeta.  
Me gusta pensar en esto como si fuera un número de la Seguridad  
Social en Estados Unidos.  
Si te fijas en los tres primeros dígitos,  
identificarán el estado y el año en que  
nació esa persona.  
Por ejemplo, si mi número de la Seguridad Social fuera 123-45-6789, los tres primeros  
dígitos podrían decir cuándo  
y dónde nací.  
Puede que fuera California en el año 1955\.  
Y que el resto, esos otros seis dígitos, van  
a identificarme de forma única.  
Pues bien, esto es lo mismo que ocurre  
con una dirección MAC.  
La primera mitad de la dirección MAC, los seis primeros dígitos,  
nos dirá quién la ha fabricado.  
¿Fue fabricado por Apple, Dell, Ralink, o lo que sea?  
La segunda mitad va a representar la máquina exacta  
a la que pertenece.  
Esto es importante para nuestra topología lógica  
porque podemos mirar la dirección MAC  
y observar el flujo de datos que pasan por nuestras redes.  
Y en este punto, no nos importa  
realmente cómo están conectados físicamente  
estos dispositivos.  
La cuestión en ese punto es de nivel uno.  
Pero ahora, en el nivel  
dos, nos preocupamos de a quién le toca hablar y transmitir para  
que otros dispositivos no hablen por encima de los demás.  
Por ejemplo, cuando imparto este curso  
en un aula, en lugar de que  
todos los alumnos griten  
sus respuestas a la vez, utilizamos  
un sistema de levantar la mano.  
Esperamos a que el profesor llame a uno de los alumnos  
y entonces podemos dejar que haga una pregunta.  
Así controlamos el flujo de información  
para que todos puedan oírse.  
En una red, utilizamos mecanismos electrónicos  
para hacer esto mismo.  
Ahora, el control de enlaces lógicos  
va a proporcionar servicios de conexión y  
permitir que sus destinatarios reconozcan  
que los mensajes han llegado realmente a donde usted  
pensaba que iban.  
Así, por ejemplo, si te llamo y te pregunto  
si has recibido mi llamada,  
puedes decir que sí y  
eso acusará recibo y entonces podremos  
pasar al siguiente mensaje.  
El control de enlace lógico hace esto en nuestras  
redes y, por ello,  
es la forma más básica de control de flujo.  
Básicamente, va a limitar la cantidad de datos  
que un emisor puede enviar a la  
vez y permitir que el receptor no se vea desbordado.  
Así que si vuelvo al ejemplo de mi clase, si estoy  
sentado allí y me muevo demasiado rápido, un estudiante  
podría levantar la mano y decir:  
"Oye Jason, no entiendo esto.  
¿Puedes ir más despacio y repetirlo? En el caso de este vídeo, puedes  
hacer una pausa o volver atrás y volver a ver  
esa parte.  
Pero en una clase,  
no pueden, así que pueden pedirme que lo repita.  
Control de enlace lógico, hace de forma similar lo  
mismo, permitiendo a un dispositivo  
hacer esta petición de menos información  
a la vez o reproducir esa información.  
El control de enlace lógico también nos  
ofrece algunas funciones básicas de control  
de errores, como permitir que el receptor informe  
al emisor si su trama de datos no se ha recibido  
o si se ha recibido dañada.  
Y lo hace utilizando una suma de comprobación.  
Como todo lo que recibe  
es una serie de unos y ceros, el  
receptor va a sumarlos todos  
y el último bit será par o impar.  
Si coincide, los suman todos y son pares, entonces  
va a suponer que esto era bueno si hubieras  
recibido un cero, lo que significa que era par.  
Si el último bit era impar, es decir, era un uno, y sumaban todos  
los números y obtenían  
un número impar, eso significaba  
que también era bueno.  
Pero si no, pueden darse cuenta de que algo  
iba mal y pedir una retransmisión del fotograma.  
Ahora la comunicación puede sincronizarse a través de  
la capa dos, según tres esquemas diferentes.  
Tenemos algo conocido como modo isócrono, que ocurre  
cuando las redes utilizan  
un reloj de referencia común, similar al síncrono, pero también crean  
franjas horarias para las transmisiones, de forma parecida a lo que  
hacíamos con la multiplexación por división en el tiempo.  
Tiene menos sobrecarga que los otros dos modos porque  
ambos dispositivos saben cuándo pueden comunicarse  
y durante cuánto tiempo exactamente.  
El segundo método que podemos utilizar se conoce como método síncrono,  
y es muy parecido al que utilizamos en la capa uno.  
Va a involucrar a los dispositivos que utilizan el mismo  
reloj, pero la razón por la que es diferente de isócrona  
es que esto nos va a permitir  
tener marcos de inicio y final y caracteres  
de control especiales para decirnos cuando vamos  
a empezar y cuando vamos a terminar en base a esos tiempos.  
Por ejemplo, si utilizo en música,  
tengo canciones que tienen varios  
compases, cosas como 3/4 o 4/4.  
Esto nos indica cuántos tiempos hay en cada compás.  
Nuestras redes funcionan de forma muy parecida,  
ya que nuestros dispositivos sólo pueden  
comunicarse a la frecuencia especificada por estos ciclos de reloj concretos.  
Debido a esto, no hay mucho tiempo libre que  
no se utilice adecuadamente, y esto se  
convierte en un gran inconveniente para el modo sincronizado.  
Y finalmente, por supuesto, tenemos asíncrono, que va a permitir  
que cada uno de nuestros dispositivos de red para  
hacer referencia a sus propios ciclos de reloj y utilizar  
sus propios bits de inicio y parada.  
De este modo, no hay control real sobre cuándo  
se permite que los dispositivos se comuniquen, lo que  
se convierte en el principal inconveniente.  
En cuanto a los dispositivos de  
capa dos, tenemos tarjetas de interfaz de  
red, puentes y conmutadores.  
A diferencia de un concentrador, que es una máquina  
tonta que se limita a recibir un mensaje  
y repetirlo, los conmutadores  
son más inteligentes.  
De hecho, pueden utilizar la lógica  
para saber qué puertos físicos están conectados a qué  
dispositivos en función de sus direcciones MAC.  
Y de este modo, pueden enviar datos  
a dispositivos específicos de la red, lo  
que nos permite coger y elegir distintas líneas  
de comunicación para ir a distintas zonas.  
Ahora hablaremos de cómo funciona esto y cómo lo hacen  
estos switches, incluyendo cosas  
como las tablas CAM usando las direcciones MAC y cómo hacen  
la conmutación a través de  
la red en lecciones posteriores.  
Y profundizaremos en ello porque  
necesitarás entenderlo para comprender  
cómo funcionan realmente las redes.  
Pero por ahora, recuerda que los conmutadores, los puentes y las direcciones  
MAC son tres grandes ejemplos de cosas que operan en  
la capa dos, la capa de enlace de datos.  
