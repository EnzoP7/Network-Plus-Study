## **Encapsulación y Desencapsulación (OSI)**

### **Concepto clave**

**Encapsulación** \= agregar información de control (cabeceras y a veces trailers) a los datos a medida que bajan por las capas OSI.  
 **Desencapsulación** \= quitar esas cabeceras cuando los datos suben por las capas OSI hasta la aplicación.

📌 **Bajan de capa 7 a 1 → se encapsula**  
 📌 **Suben de capa 1 a 7 → se desencapsula**

---

## **Analogía simple (para fijarlo)**

* Escribes una carta → datos

* La metes en un sobre → encapsulación

* Tu abuela la saca del sobre → desencapsulación

Cada capa agrega su “sobre” con información propia.

---

## **PDU – Unidades de Datos por Capa**

| Capa OSI | Nombre de la PDU |
| ----- | ----- |
| Capa 7–5 | Datos |
| Capa 4 | Segmento (TCP) / Datagramas (UDP) |
| Capa 3 | Paquete |
| Capa 2 | Trama |
| Capa 1 | Bits |

---

## **Qué agrega cada capa (lo importante para el examen)**

### **🔹 Capa 7 – Aplicación**

* Agrega metadatos del protocolo usado

* Ej: HTTP, FTP, SMTP, DNS

---

### **🔹 Capa 6 – Presentación**

* Formato de datos

* Compresión

* Cifrado

---

### **🔹 Capa 5 – Sesión**

* Control de sesiones

* Inicio, mantenimiento y cierre de comunicación

---

### **🔹 Capa 4 – Transporte**

Aquí pasa lo **crítico**.

#### **TCP (confiable)**

* Cabecera mínima: **20 bytes**

* Campos importantes:

  * Puerto origen

  * Puerto destino

  * Número de secuencia

  * ACK

  * Ventana

  * Checksum

  * **Banderas de control**

##### **Banderas TCP (muy preguntadas):**

* **SYN** → iniciar conexión

* **ACK** → confirmar recepción

* **FIN** → cerrar conexión

* **RST** → resetear conexión

* **PSH** → prioridad de datos

* **URG** → procesar inmediatamente

📌 Handshake TCP:  
 **SYN → SYN-ACK → ACK**

---

#### **UDP (no confiable)**

* Cabecera de **8 bytes**

* Campos:

  * Puerto origen

  * Puerto destino

  * Longitud

  * Checksum (opcional)

📌 UDP \= rápido, sin control, sin conexión

---

### **🔹 Capa 3 – Red (IP)**

Agrega direcciones **IP**.

Campos importantes:

* IP origen

* IP destino

* TTL (Time To Live)

* Protocolo (TCP o UDP)

📌 Aquí trabajan los **routers**

---

### **🔹 Capa 2 – Enlace de datos (Ethernet)**

Agrega direcciones **MAC**.

Campos clave:

* MAC origen

* MAC destino

* EtherType (IPv4 / IPv6)

* VLAN (opcional – 802.1Q)

📌 Aquí trabajan los **switches**

---

### **🔹 MTU (Muy importante)**

* MTU Ethernet por defecto: **1500 bytes**

* Más de 1500 bytes → **Jumbo Frames**

* Payload mínimo:

  * 46 bytes sin VLAN

  * 42 bytes con VLAN

---

### **🔹 Capa 1 – Física**

* Bits (0 y 1\)

* Señales eléctricas, ópticas o radio

---

## **Flujo real del tráfico (mentalízalo así)**

1. Aplicación crea datos

2. Baja por capas → se encapsula

3. Viaja como bits

4. Switch → revisa MAC (capa 2\)

5. Router → revisa IP (capa 3\)

6. Llega al host destino

7. Sube capas → se desencapsula

8. La aplicación entiende los datos

---

## **Resumen express para el examen**

* **Puertos → capa 4**

* **IP → capa 3**

* **MAC → capa 2**

* **Encapsular \= bajar**

* **Desencapsular \= subir**

* **TCP \= confiable / UDP \= rápido**

* **MTU estándar \= 1500 bytes**

Transcripcion:Encapsulación y desencapsulación.  
En esta lección, vamos a hablar  
de encapsulación y desencapsulación.  
La encapsulación es el proceso de poner cabeceras  
y a veces trailers alrededor de algunos de nuestros datos.  
Piénsalo así.  
Acabas de terminar de escribir una carta a tu  
abuela y ahora quieres enviársela.  
Bueno, para hacer eso, tienes que meterlo en un sobre.  
Ahora, cuando metes la carta en el sobre,  
en realidad la estás encapsulando.  
Ahora, una vez que tu abuela recibe ese  
sobre, quiere poder leerlo,  
por lo que tiene que sacar la carta del sobre  
para poder leerla.  
Este proceso se conoce como decapsulación porque  
estamos eliminando la encapsulación  
que se aplicó anteriormente.  
Ya sé que es un ejemplo tonto, pero es exactamente  
lo que ocurre cuando enviamos  
datos por nuestras redes.  
Se encapsula y desencapsula  
continuamente a medida que sube o  
baja por las capas del modelo OSI.  
Si bajamos las capas OSI de siete a una, encapsulamos  
nuestros datos.  
Si subimos desde la capa uno hasta la siete,  
decapsulamos nuestros datos.  
Veamos cómo funciona  
esto en el mundo real.  
En el modelo OSI, utilizamos unidades de datos de protocolo  
o PDU para transmitir nuestros datos.  
Una unidad de datos de protocolo no es más que una unidad de información que  
se transmite dentro de una red informática.  
En el modelo OSI, se llaman simplemente L, el número  
de capa y PDU, por ejemplo, L7 PDU es una PDU de capa 7\.  
Este tipo de terminología se puede  
utilizar para cada una de las capas que  
tenemos, pero también tenemos nombres  
especiales para las PDU cuando cada una de las capas 1, 2, 3 y 4\.  
Para la capa uno, los llamamos bits.  
Para la capa dos, los llamamos marcos.  
Para la capa tres, la llamamos paquetes.  
Y la capa cuatro, la llamamos  
segmentos si usamos TCP, o datagramas si usamos UDP.  
Ahora, cuando un usuario crea datos y  
quiere enviarlos a través de una  
red, va a introducirlos en una aplicación  
en la capa de aplicación, la capa siete.  
A estos datos se les añade una cabecera de capa siete que  
contiene metadatos con los parámetros  
acordados por la aplicación específica.  
Así que si estás usando HTTP o estás  
usando FTP, eso va a tener  
metadatos específicos para ese tipo de datos.  
A continuación, esa información se transmitirá a la capa seis,  
donde se encapsularán la cabecera y los datos  
de la capa siete y se añadirá  
su propia cabecera de capa seis, que contiene  
sus propios metadatos con información  
sobre los formatos de presentación  
o cifrado utilizados.  
A continuación, va a pasar esto a la capa cinco, donde encapsula  
el encabezado de la capa seis y los datos  
de la capa seis, y luego va a añadir  
su propio encabezado de la capa cinco basado en los  
metadatos sobre la sesión.  
Como puede ver, es como coger una carta,  
o en este caso datos, envolverla en un sobre y luego  
escribir información en ese sobre.  
Ese es nuestro encabezado.  
Cuando se lo entreguemos a la siguiente  
persona, ésta lo meterá en un sobre  
y escribirá sus propios metadatos en el exterior del sobre  
y luego se lo pasará a la siguiente persona.  
Y seguimos haciendo esto a medida que bajamos por  
las capas hasta llegar a la capa uno.  
Las cabeceras que se añaden en las capas 4, 3, 2 y 1 son muy específicas  
y ayudan a garantizar que el  
mensaje llegue a su destino  
final.  
Así que echemos un vistazo a la cabecera que se añade capa cuatro,  
la capa de transporte.  
Ahora, si recuerdas, la capa de transporte  
utiliza diferentes protocolos como TCP o UDP.  
La cabecera TCP tiene 10 campos obligatorios, con  
un total de 20 bytes de información.  
Esto incluye nuestro puerto de origen, el puerto de destino,  
el número de secuencia, el número de acuse de recibo, el  
desplazamiento de datos TCP, los datos de reserva, que actualmente  
siempre se va a poner a cero porque no se  
utiliza realmente.  
Las banderas de control, el tamaño de la ventana, la suma de comprobación  
TCP, el puntero urgente y los datos opcionales mTCP.  
Ahora bien, no es necesario conocer todos estos campos en profundidad,  
pero hay un par que son bastante importantes.  
Por ejemplo, los puertos de origen y destino son  
bastante importantes de entender  
porque esto ayuda a determinar de dónde se está  
enviando la información y a dónde se está enviando y permite  
que atraviese un cortafuegos yendo a los  
puertos correctos.  
Además, el número de secuencia y los números  
de acuse de recibo se van a utilizar para garantizar  
que todos los datos son recibidos correctamente por  
el destino cuando son enviados por el transmisor  
original.  
Esto también es importante cuando se utiliza TCP.  
Otro concepto importante en la cabecera TCP son  
las banderas de control.  
Hay seis banderas de control que se utilizan  
para gestionar el flujo de datos antes, durante y  
para detener la comunicación de datos cuando haya terminado.  
Ya deberías estar familiarizado  
con el apretón de manos a tres bandas.  
Esto utiliza el paquete syn que envía el cliente,  
el paquete syn ack que envía el servidor y el  
paquete ack que el cliente devuelve  
al servidor al final.  
Estos paquetes se envían utilizando las banderas  
TCP de syn o ack dentro de su cabecera TCP.  
Ahora, además de estas banderas  
syn y ack, también hay otras  
cuatro: Fin, reset, push y urgent.  
En primer lugar, tenemos la bandera syn o bandera de sincronización.  
Es, con diferencia, el indicador más conocido  
en las comunicaciones TCP, ya que se utiliza para  
sincronizar la conexión  
durante el handshake a tres bandas.  
A continuación, tenemos la bandera ack o acuse de recibo.  
También se utiliza durante el apretón de manos  
a tres bandas, pero además lo utilizamos  
para acusar recibo de todos los  
paquetes durante la comunicación.  
El paquete fin o terminado se utiliza  
para romper la conexión virtual creada  
por el apretón de manos a tres bandas y la bandera syn.  
La bandera fin siempre aparece cuando se intercambian  
los últimos paquetes entre un cliente y un servidor,  
y el host ya está listo para cerrar esa conexión.  
A continuación, tenemos la bandera RST o bandera de reinicio.  
Se utilizará cuando un cliente  
o servidor reciba un paquete que no esperaba durante  
la conexión actual.  
Por ejemplo, si intentaras establecer una  
conexión con un servidor que no quiere aceptar nuevas conexiones,  
podría devolverte una bandera  
RST o reset para informar a tu cliente de que no está  
aceptando conexiones y rechazar  
automáticamente tu petición.  
La siguiente que tenemos es una bandera PSH o empuje.  
Ahora, se utiliza una bandera  
push para garantizar que los datos tienen  
prioridad y se procesan en los extremos emisor o receptor.  
En la mayoría de los casos, este indicador se añade a un paquete al principio  
o al final de una transferencia de datos.  
La última bandera que tenemos es URG o la bandera urgente.  
La bandera urgente es como la bandera push,  
e identifica los datos entrantes como urgentes.  
Ahora bien, la principal diferencia aquí entre  
push y urgente es que push es utilizado por el emisor para  
indicar datos con un nivel de prioridad superior.  
Ahora bien, urgente, por otro lado,  
se envía para decirle al destinatario que lo procese inmediatamente e ignore  
cualquier otra cosa que haya en la cola.  
En caso de urgencia, los paquetes podrían  
violar el orden de prioridad "primero en entrar, primero en salir".  
Por lo tanto, sólo debe ser  
utilizado por determinadas aplicaciones cuando sea necesario.  
Ahora, si estás usando UDP en lugar de TCP, estarás usando  
el protocolo de datagramas de usuario.  
Ahora examinamos la cabecera del protocolo de datagramas de usuario.  
Esta es otra capa de transporte o encabezado de capa cuatro  
que se va a utilizar en nuestras redes.  
Recuerde que UDP no es fiable y es un protocolo  
sin conexión, por lo que su cabecera  
es significativamente más pequeña que TCP.  
Con UDP, sólo tenemos una cabecera de ocho bytes.  
En lugar de la cabecera de 20 bytes utilizada en TCP.  
UDP sólo tiene cuatro campos que se utilizan.  
El puerto de origen, el puerto de destino, la longitud y la  
suma de comprobación.  
Los puertos de origen y destino  
son iguales a los utilizados en TCP.  
Dictan de dónde vienen los  
datos y a dónde van.  
La longitud se utiliza para  
indicar cuántos bytes tiene el paquete UDP en total,  
incluyendo la cabecera y sus datos.  
La suma de comprobación no es un campo obligatorio,  
sino que puede utilizarse para proporcionar cierta validación  
de que los datos UDP enviados se han recibido realmente con  
cierto nivel de integridad.  
A continuación, bajemos a la capa tres, la capa de red.  
A medida que bajamos otra capa,  
vamos a encapsular de nuevo los datos y añadir una cabecera.  
Esta vez vamos a añadir la cabecera  
IP o protocolo de Internet.  
La cabecera IP va a contener varios campos, incluyendo  
la versión IP, la longitud de la cabecera IP, el tipo de servicio,  
que fue definido por la norma, pero  
nunca realmente utilizado.  
La longitud total del paquete y la cabecera,  
el identificador, las banderas, el  
desplazamiento fragmentado, el tiempo de vida, el protocolo,  
la suma de comprobación de la cabecera, la IP de origen, la IP de destino  
y las opciones y el relleno.  
Ahora, a medida que bajamos por las capas, vamos  
a llegar a la capa dos, la capa de enlace de datos, y esto va  
a encapsular los datos mediante la  
adición de un encabezado Ethernet.  
Ahora bien, esta cabecera sólo incluye unas pocas cosas,  
entre ellas una dirección MAC de destino, la  
dirección MAC de origen, el campo EtherType y una etiqueta  
VLAN opcional que utiliza IEEE 802\. 1Q o IEEE  
802\. 1AD.  
Sin embargo, hablaremos más  
sobre las VLAN en otro vídeo,  
porque es un concepto importante.  
Hablemos de una dirección MAC.  
Una dirección MAC es una dirección física que se utiliza  
para identificar una tarjeta de red en su red de área local.  
Esto permite a nuestro origen encontrar nuestro destino utilizando  
este tipo de direccionamiento de capa dos.  
Esto es lo que procesan los conmutadores de tu red.  
Ahora, el campo EtherType  
se utiliza para indicar qué protocolo está encapsulado  
en la carga útil de esa trama.  
Así que si estás usando IPV4 o IPV6, esto se puede  
indicar aquí usando el campo EtherType.  
Ahora, además de la cabecera ethernet,  
una trama que se envía en la capa dos también contendrá una carga útil.  
En ethernet, la carga útil mínima es de 42  
bytes si se utilizan VLAN y de 46 bytes  
si no se utilizan VLAN.  
Cuando intentas enviar una  
carga útil, hay un tamaño máximo conocido como MTU o  
unidad de transmisión máxima.  
Cuando hablamos de cargas útiles, se trata de los datos que  
intentamos enviar a través de la red.  
Por defecto, ethernet utiliza una MTU de 1500 bytes  
como tamaño máximo.  
Ahora bien, si la carga útil supera los 1.500 bytes, hay  
que tener en cuenta lo que se conoce como trama jumbo.  
Esto sólo significa que la trama  
va a ser mayor de 1500 bytes.  
Configura esto en tu switch, vas a reconfigurar  
tu tamaño MTU o tu tamaño máximo de unidad de transmisión  
a más de 1500 bytes.  
De acuerdo, acabamos de cubrir un montón de información,  
pero repasemos un par de conceptos principales.  
En primer lugar, recuerde, como los datos se mueven  
de la capa siete a la capa uno, vamos a encapsular esos datos.  
Así que a medida que bajamos por las capas OSI, vamos a encapsular esos  
datos y añadir una cabecera en cada una de esas capas.  
En la capa cuatro, vamos a añadir nuestros  
puertos de origen y destino.  
En la capa tres, añadimos nuestras direcciones  
IP de origen y destino.  
En la capa dos, añadimos nuestras  
direcciones MAC de origen y destino.  
Ahora, una vez que llegamos a la capa uno,  
simplemente estamos transmitiendo nuestras tramas de capa dos  
como una serie de unos y ceros sobre el medio cuando es recibido  
por el siguiente dispositivo.  
Por ejemplo, un conmutador va  
a recomponer las tramas a partir de las señales eléctricas,  
ópticas o de radiofrecuencia que ha recibido  
a través de la capa uno.  
Ahora va a decapsular la información de capa dos leyendo  
la cabecera ethernet.  
Si la MAC de destino está en uno de los puertos del  
switch, le enviará el mensaje.  
Si no, lo reenviará a su pasarela por defecto,  
que es un router.  
Este router decapsula entonces los datos a la capa tres,  
y lee la dirección IP de destino.  
Si está en su red, reenviará  
los datos a ese dispositivo.  
Si no, va a volver a encapsular los datos y enviarlos  
a través de su puerta de enlace predeterminada,  
y luego este proceso continuará hasta que  
se encuentre el destino final o host.  
Ahora, una vez que se encuentra ese host, va a seguir decapsulando  
esa información hasta la capa siete donde su aplicación  
puede leer y entender los datos  
subyacentes.  
Ahora, vamos a cubrir mucho más acerca  
de cómo esta transferencia de datos se produce cuando  
hablamos de switches y routers  
más adelante en este curso.  
Pero por ahora, esto es lo básico que tienes que entender.  
