**Concepto Clave**  
 La **capa 4 – Transporte** se encarga de la **entrega extremo a extremo** de los datos y define **cómo se transportan**, **con qué nivel de fiabilidad** y **en qué orden**. En esta capa los datos se llaman **segmentos (TCP)** o **datagramas (UDP)**, y los protocolos clave son **TCP** y **UDP**.

---

**TCP (Transmission Control Protocol)**

* **Orientado a la conexión** y **fiable**.

* Usa el **handshake de tres vías**: **SYN → SYN-ACK → ACK**.

* Garantiza **entrega**, **orden correcto**, **retransmisión** y **acuse de recibo (ACK)**.

* Implementa **windowing** (control de flujo dinámico) y **buffering**.

* Se usa cuando **no se puede perder información**: **web**, **banca**, **e-commerce**, **correo**, **transferencia de archivos**.

**Puntos clave para el examen:**

* TCP \= **segmentos**, **ACK**, **secuenciación**, **retransmisión**.

* Más **sobrecarga**, pero **máxima fiabilidad**.

---

**UDP (User Datagram Protocol)**

* **No orientado a la conexión** y **no fiable**.

* No hay handshake, ni ACK, ni retransmisión, ni secuenciación.

* Envía **datagramas** bajo el modelo *“dispara y olvídate”*.

* Mucha **menor sobrecarga** → **mayor rendimiento**.

* Ideal para **audio y video en streaming**, **VoIP**, **gaming online**.

**Puntos clave para el examen:**

* UDP \= **datagramas**, **sin conexión**, **sin garantía**.

* Se prioriza **velocidad sobre precisión**.

---

**TCP vs UDP (comparación crítica Network+)**

* **Fiabilidad**: TCP ✅ | UDP ❌

* **Handshake**: TCP ✅ | UDP ❌

* **Retransmisión**: TCP ✅ | UDP ❌

* **Secuenciación**: TCP ✅ | UDP ❌

* **Sobrecarga**: TCP alta | UDP baja

* **Uso típico**:

  * TCP → datos críticos

  * UDP → streaming y tiempo real

---

**Windowing (ventanas)**  
 Permite a TCP **ajustar dinámicamente** cuántos datos se envían por segmento:

* Muchas retransmisiones → **se cierra la ventana**.

* Pocas retransmisiones → **se abre la ventana**.

👉 Objetivo: **máximo rendimiento con el menor número de errores**.

---

**Buffering (almacenamiento en búfer)**

* Los routers y sistemas almacenan temporalmente **segmentos** cuando el **ancho de banda no alcanza**.

* Evita pérdida inmediata de datos ante **congestión**.

* Si el búfer se llena → **los segmentos se descartan**.

👉 Clave en cuellos de botella y enlaces WAN más lentos.

---

**Dispositivos y funciones de Capa 4 (examen)**

* **Protocolos**: **TCP**, **UDP**

* **Dispositivos**:

  * **Firewalls** (bloqueo por **puerto y protocolo**)

  * **Load balancers**

  * **WAN optimizers / accelerators**

⚠️ Ejemplo clásico de examen:  
 Bloquear **TCP puerto 80** \= **control en Capa 4**

---

**Analogía del mundo real**

* **TCP** es como **correo certificado**: envías, te confirman, y si algo falta, se reenvía.

* **UDP** es como **hablar por walkie-talkie**: hablas rápido, si algo se pierde, seguís igual.

Transcripcion:Ahora, segmento es nuestro tipo de datos aquí cuando  
estamos tratando con la capa de transporte.  
Cuando hablamos de segmentos y datagramas,  
nos referimos a la capa de transporte.  
Ahora, como hablamos de datagramas,  
vamos a entrar en ellos un poco más tarde en profundidad.  
Pero por ahora, centrémonos en los dos  
protocolos que tenemos dentro de  
la Capa 4, que son los protocolos TCP y UDP.  
Y también vamos a introducir  
un par de características adicionales de fiabilidad,  
conocidas como windowing y buffering.  
¿Qué es el TCP?  
TCP es un protocolo de control de transmisión.  
Es un protocolo orientado a la conexión,  
lo que significa que es una forma  
fiable de transportar segmentos a través de nuestra red.  
Ahora, si un segmento se  
cae, el protocolo pedirá acuse de  
recibo cada vez.  
Si no recibe ese acuse de recibo,  
volverá a enviar esa información.  
Es por eso que llamamos a esto un protocolo de conexión completa,  
porque tiene este tipo de información de dos vías donde  
te estoy enviando información  
y estoy verificando que realmente la recibiste  
escuchando que la recibiste  
y me das una respuesta.  
Ahora, vamos a ver este pequeño diagrama  
aquí en la pantalla por un segundo.  
Vas a ver que tengo un cliente a la izquierda  
y un servidor a la derecha.  
Ahora, el cliente va a enviar lo que se llama un paquete  
SYN, o un paquete de sincronización,  
al servidor.  
Ahora, cuando el servidor  
recibe eso, va a enviar de vuelta un acuse de recibo de sincronización al  
cliente, conocido como SYN-ACK.  
Ahora, cuando el cliente recibe ese acuse de recibo,  
va a enviar de vuelta su propio acuse de recibo al servidor.  
Esto se conoce como ACK.  
Ahora bien, cuando hacemos esto SYN, SYN-ACK, ACK,  
esto es lo que llamamos un apretón de manos de tres vías.  
Básicamente, el cliente dice: "Oye,  
servidor, ¿estás listo para obtener información? Y entonces el servidor dice:  
"Claro, ¿por qué no?  
"Envíame información. Y el cliente dice:  
"Vale, aquí viene. Y entonces la transmisión  
va a comenzar.  
Porque hemos establecido ese apretón de manos a tres bandas  
y sabemos que ambas partes están dispuestas a comunicarse.  
"Ahora, ¿estás listo? "Sí, así  
es. "Aquí  
viene. Ahora, cada vez que estos  
datos, que llamamos segmento,  
se envían a través  
de la red, va a haber un acuse  
de recibo, y eso nos dice que hubo una comunicación  
bidireccional exitosa.  
Ahora bien, si el servidor está  
esperando recibir 100 piezas de información,  
pero sólo recibió 98 de ellas, va a decirle  
al cliente: "Oye, me dijiste  
que me ibas a enviar 100 cosas, "pero sólo me enviaste  
98".  
"Mándame esas dos cosas que me faltan. Y entonces se produce  
una retransmisión.  
De esta manera, la comunicación puede seguir adelante, y siempre  
podemos asegurarnos de  
que estamos recibiendo lo que se  
supone que debemos porque tenemos este reenvío de  
los paquetes a través de la red.  
Ahora se utiliza para todos los datos de  
la red que deben asegurarse para llegar a su destino final.  
Me gusta pensar en esto como en el correo certificado.  
Si quiero enviar un mensaje a Hacienda, por ejemplo, quiero  
asegurarme de que lo reciban  
y no se pierda en el correo.  
Así que puede que pague un poco más para  
obtener un recibo certificado  
que, cuando llegue allí,  
tengan que firmar  
y me lo envíen por correo.  
Así, cuando me devuelvan el recibo,  
sabré que Hacienda ha recibido mi paquete postal.  
Así funciona el TCP.  
Ahora, por otro lado,  
tenemos otro protocolo conocido como UDP.  
UDP es lo que llamamos un protocolo sin conexión, lo que significa  
que no tiene que esperar conexiones.  
UDP son las siglas en inglés del protocolo de datagramas de usuario.  
Y la razón por la que lo llamamos datagrama  
es porque si estás usando UDP, estás usando  
este tipo de datos.  
Se llama datagrama.  
Y así, para el examen,  
quiero que recuerdes  
que la Capa 4 es para segmentos casi exclusivamente porque  
la usamos con TCP.  
Pero si estás usando UDP, esto  
ahora se llama datagrama.  
Así que si tienes un datagrama o un segmento,  
estás en la Capa 4\.  
Ahora, cuando hablamos de UDP, UDP  
no es fiable, y transmite segmentos  
llamados datagramas, y si se pierden,  
el remitente nunca  
sabrá que ha ocurrido.  
Ahora bien, ¿por qué querría enviar cosas  
de las que el remitente no se entera  
y no recibo ningún tipo de acuse de recibo?  
Bueno, UDP es realmente bueno para el streaming de audio y visual, ya que  
envía una gran cantidad de datos y hay mucho  
menos sobrecarga cuando se utiliza UDP porque no tenemos  
que constante de tres vías de apretón de manos  
para establecerlo y no  
tenemos todos los controles y equilibrios  
que se asocian mediante el uso de TCP.  
Así que usando UDP, realmente  
puedes aumentar el rendimiento de tu red porque  
vas a tener cero retransmisiones.  
Acabarás dejando caer información.  
¿No es eso malo?  
¿Por qué querríamos soltar información?  
Bueno, para ciertas aplicaciones,  
realmente no importa.  
Por ejemplo, estás viendo este vídeo ahora mismo,  
y si yo me saliera una centésima de segundo, ¿te  
darías cuenta?  
Bueno, probablemente no lo harías.  
Y es por eso que UDP es tan bueno porque  
podemos dejar caer uno 1/100ths del tiempo aquí y  
realmente nunca vas a notarlo, y no  
habrá una retransmisión.  
Pero con TCP, va a dar lugar a mucho  
más buffering porque tienes que esperar  
y luego conseguir que te  
lo reenvíen y luego ponerlo  
en el lugar correcto y luego  
reproducirlo.  
Y debido a ese reconocimiento y esa sobrecarga  
por cada segundo de este vídeo, va a terminar  
haciéndolo mucho más grande y utilizando  
mucho más ancho de banda.  
Y esa es una de las grandes razones por las que utilizamos  
UDP para la transmisión de vídeo y audio.  
Ahora, vamos a hacer un pequeño resumen rápido aquí de TCP versus UDP porque  
este es un concepto muy, muy importante.  
De hecho, si tienes tus notas fuera ahora mismo,  
yo apuntaría este gráfico que  
te voy a contar ahora mismo  
mientras hablamos de TCP frente a UDP, porque  
realmente es así de importante.  
En primer lugar, TCP es fiable.  
Tiene un handshake de tres  
vías, mientras que UDP no es muy fiable.  
Es un protocolo poco fiable  
porque no hay un apretón de manos a tres bandas.  
TCP es lo que llamamos un protocolo orientado a la conexión  
o un protocolo de conexión completa, porque tenemos  
ese apretón de manos a tres bandas  
y los acuses de recibo.  
Pero UDP no tiene conexión.  
Es un método de "dispara y olvídate".  
Empiezo a enviar información  
y espero que la recibas.  
TCP utiliza la retransmisión de segmentos y el control de flujo que  
se maneja a través de ventanas,  
de las que vamos a hablar más en un segundo.  
En cambio, en UDP  
no hay retransmisión ni ventanas.  
Con TCP, tenemos segmentación de nuestra secuenciación de todos  
nuestros diferentes segmentos.  
Con UDP, no hay secuenciación.  
Ahora, lo que esto significa es que, a medida  
que envío todo, voy a enviarlo en el orden correcto,  
del 1 al 100\.  
Haré esto tanto para TCP como para UDP.  
Ahora bien, si te pierdes algunas de  
esas piezas, o llegan en un orden  
diferente porque toman caminos diferentes por  
la red, con TCP, están secuenciadas, así que  
sabe que tienes de 1 a 1.000, y las vuelve  
a poner en la secuencia correcta.  
Con UDP, cualquiera que sea la forma en que se reciba,  
así es como se transmitirá.  
Y así puede estar  
entrando, 1, 50, 2, 500, 3, 4, 5, 6, 20, en cualquier orden aleatorio  
como ese.  
Y así es como vas a oírlo.  
En el caso del vídeo, es posible que oigas algunos  
saltos o chirridos agudos o algo parecido  
porque uno de esos fotogramas  
puede haberse desordenado.  
Ahora, cuando volvamos  
a TCP, va a reconocer cada uno de esos segmentos.  
Y así tenemos reconocimiento.  
Si no lo recibo, sé  
que no lo he recibido y  
puedo hacer que me lo retransmitan y volver a recibirlo.  
Con UDP, no hay acuse de recibo.  
Así que, de nuevo, UDP tiene mucha menos sobrecarga porque  
no hay conexión, no hay ventanas, no hay retransmisión,  
no hay secuenciación y no hay acuse de recibo.  
Ahora bien, si tienes que hacer llegar  
algo y quieres asegurarte de que la persona  
lo ha recibido, tienes que utilizar TCP como protocolo de elección.  
Por eso vamos a utilizar el TCP para la  
banca, los sitios web, el comercio  
electrónico y cosas así.  
Pero si tenemos algo que  
contiene muchos datos, como audio o vídeo en streaming,  
UDP funciona realmente bien porque no necesitamos  
obtener cada fragmento  
de ese archivo.  
Podemos saltarnos un poco  
aquí y allá, y eso está bien.  
Al principio de la lección,  
mencioné un concepto conocido como ventana, y dije  
que llegaríamos a él más tarde.  
Bueno, aquí estamos.  
Vamos a hablar de las ventanas.  
Ahora bien, ¿qué es el windowing?  
Windowing va a permitir a los clientes  
ajustar la cantidad de datos en cada segmento a medida  
que avanza en la transmisión.  
De esta manera, podemos ajustar  
continuamente para enviar más o menos datos para  
cada segmento que se está transmitiendo.  
La idea de las ventanas es que  
si estás enviando datos y recibes  
muchas retransmisiones, puede que estés  
enviando demasiada información.  
Así que tienes que reducirlo  
y cerrar un poco la ventana, para  
que envíes menos cada vez.  
Si no recibes ninguna retransmisión, significa que  
probablemente no vas lo suficientemente rápido.  
Así que, en su lugar, podemos abrir esa  
ventana y enviar más datos con cada uno de esos segmentos.  
Y entonces, si empezamos  
a tener muchas más de esas retransmisiones ocurriendo  
de nuevo, bueno, empezamos a cerrar esa ventana.  
Así que siempre estamos abriendo y cerrando la ventana  
para maximizar nuestro rendimiento y nuestro ancho de banda aquí.  
Así que si alguna vez has copiado un archivo a través  
de una red en una máquina Windows,  
probablemente habrás visto cuando se inicia ese archivo  
de película y empieza  
a decir: "Oye, te quedan 20 minutos",  
y luego baja a cinco minutos restantes, luego salta  
a 50 minutos restantes, y luego a 30 minutos restantes, y luego a una hora, y luego baja a tres minutos.  
Y le cuesta mucho calcular cuánto  
tiempo va a tardar en mover  
ese archivo tan grande de la unidad  
compartida a tu ordenador con Windows.  
¿Por qué?  
Bueno, eso es windowing en el trabajo.  
Lo que ocurre aquí  
es que a medida que hay problemas en  
la red y hay muchas más retransmisiones,  
la ventana disminuye, se hace más pequeña.  
Y eso significa que tenemos que enviar más segmentos  
para transmitir todos esos  
datos, lo que lleva más tiempo.  
Ahora, cuando las cosas van mejor  
y la red vuelve a fluir, esa ventana  
se abre y podemos enviar  
menos segmentos con más datos cada vez, y eso va a acabar disminuyendo  
el tiempo o haciéndolo bajar.  
Así que lo que sucede aquí es, como se puede ver en la pantalla, digamos  
que esa pequeña cosa verde es lo que estoy enviando,  
y empiezo a enviar la información.  
Pero ese rojo empieza a subir hasta el punto  
de que empezamos a no poder seguirle el ritmo.  
Así que volveremos a bajar, y entonces  
el rojo puede volver a subir, y entonces  
volveremos a bajar, y así seguiremos.  
Esperemos que el rojo y el verde acaben  
coincidiendo en un nivel superior al que tenían  
al principio.  
Y así, mientras abrimos esa ventana  
y la cerramos, podemos empezar  
despacio y luego ir más rápido  
abriendo esa ventana y cada vez más rápido hasta  
que tengamos problemas, y entonces empezaremos  
a cerrarla de nuevo.  
Y seguiremos haciéndolo una y otra vez hasta que consigamos  
el mejor ancho de banda posible, mientras intentamos  
empujar tantos datos como podamos.  
Así, por ejemplo, si empiezo a contarte números,  
empezaré a ir despacio.  
Uno, dos, tres.  
Eso es bastante lento, ¿verdad?  
Dirás: "Vale, vale, lo tengo, Jason.  
"Puedes ir más rápido. Así que empezaré  
a hablar más rápido.  
Uno, dos, tres, cuatro, cinco.  
"Vale, eso sigue siendo bueno.  
"Intentémoslo de nuevo. Uno, dos, tres, cuatro,  
cinco.  
"Oh, espera, espera, espera.  
"Eso es demasiado rápido, Jason. Vale, déjame ir  
más despacio.  
Uno, dos, tres, cuatro, cinco.  
Lo tienes, ¿vale?  
Y seguimos haciéndolo.  
Esa es la idea de las ventanas.  
Aceleraré y ralentizaré hasta  
que no tengas ningún error  
al copiar lo que digo.  
Esa es la idea.  
Y queremos poder enviarle toda la información  
lo más rápido posible con el  
menor número de retransmisiones, pero  
obteniendo el máximo rendimiento.  
Ahora, el siguiente concepto del que queremos hablar es el buffering.  
Si alguna vez has visto un vídeo en línea, probablemente  
te habrás enfrentado alguna vez al almacenamiento en búfer.  
Ahora, dispositivos como los routers  
tienen una memoria especial que  
almacena segmentos si  
el ancho de banda no está disponible.  
Ahora, esto se llama el buffer.  
Cuando esté disponible,  
empezará a transmitir  
el contenido de ese búfer  
y se vaciará.  
Lo mismo ocurre cuando intentas cargar un vídeo.  
Si la red está congestionada,  
captará mucha información al principio  
en previsión de que vayas a  
verlo más rápido de lo que vas  
a poder descargar el resto del vídeo.  
Y esta es la idea con nuestro buffer  
en nuestros routers también.  
Pero si el búfer se va a desbordar, y en un router  
sólo tienes un espacio limitado y empiezas  
a meter demasiada información ahí porque  
no puedes enviarla, ¿qué va  
a acabar pasando?  
Te quedas sin memoria.  
Y cuando te quedes sin memoria,  
los segmentos caerán.  
Veamos un ejemplo de  
cómo va a funcionar el buffering.  
Echemos un vistazo al buffer del router.  
Y aquí tenemos el Router 4 en nuestro diagrama.  
Fíjate en que es como el punto central de este diagrama.  
Ahora, tengo cosas entrando desde el enrutador número seis y el  
enrutador número uno y el enrutador número tres.  
Así que si miro todos  
esos, hay 100 megabits, 100 megabits y 10 megabits.  
Eso es una posibilidad de 210 megabits por segundo  
de información entrando en el Router 4\.  
Ahora, si necesita enviar esa información  
al Router 5 y sólo hay una  
conexión de 50 megabits, puedes ver rápidamente  
que va a haber un cuello  
de botella aquí.  
Ahora, lo que va a terminar sucediendo  
para nosotros es que el Router 4 va a tener que  
atrapar toda esa información extra en su buffer.  
Y cuando tenga más disponibilidad,  
enviará esa información al Router 5 y vaciará  
su buffer.  
Usted se preguntará: "¿Por qué diseñar una red de esta manera? Bueno, a menudo lo que sucede aquí es que no  
necesariamente va  
a haber una utilización del 100% desde el  
Router 4 al Router 5\.  
Quizá sea nuestra conexión WAN exterior  
que sale a Internet.  
De hecho, es posible que el enrutador 1 sólo le  
esté enviando 10 ó 15 megabits por segundo en este momento,  
y que el enrutador 3 le esté enviando 30, y  
que el enrutador 6 le esté enviando uno, lo  
que es todo, sumado, menos de 50, por lo que no se produciría  
buffering.  
Ahora, también existe la posibilidad  
de que el Router 1 y el Router 3 nos envíen más información, y eso puede provocar  
que se produzca un buffering.  
Porque el Router 4 no puede enviar suficientes datos  
al Router 5 a través de esa  
conexión de 50 megabits por segundo.  
Esta es la idea.  
Queremos almacenar cosas en el búfer  
y retenerlas, y luego, cuando  
tengamos espacio, podemos enviar esa información,  
borrar el búfer y seguir avanzando.  
Porque, cuando observamos sus redes, lo  
más probable es que no todos los dispositivos se estén  
comunicando al 100% de su capacidad todo el tiempo.  
Y así podemos pagar  
por una conexión más pequeña con el mundo exterior,  
esa conexión de 50 megabits, en  
lugar de pagar por  
una conexión de fibra grande y cara de  
un gigabit por segundo.  
Así podemos mantener nuestros costes  
bajos sabiendo cuál es la utilización de nuestra red durante  
un largo periodo de tiempo.  
Ahora, eso entra en algunos conceptos más avanzados que,  
a medida que trabajas como ingeniero de redes,  
empezarás a trabajar en esos diseños.  
Y como el ancho de banda es cada vez más barato,  
cada vez es menos importante para nosotros, al menos  
en el entorno de la pequeña oficina o la oficina en casa.  
Pero en las grandes empresas,  
esto es un gran problema.  
Ahora bien, ¿cuáles son algunos ejemplos de dispositivos de Capa 4?  
Bien, tenemos TCP y UDP como protocolos para la Capa 4\.  
Así que si ves TCP y UDP, sabes que  
estás tratando con la Capa 4\.  
También tenemos aceleradores de  
WAN que intentan comprimir los paquetes  
IP y los envían a través de esos  
aceleradores para que pasen  
más rápido por la red.  
También tenemos equilibradores de carga y cortafuegos  
que pueden operar en la Capa 4 bloqueando  
y permitiendo que diferentes puertos y protocolos pasen a través  
de ellos.  
Por ejemplo, si alguna vez has ido a tu cortafuegos  
y has bloqueado un puerto como el Puerto 80 sobre TCP, bueno,  
eso es un bloqueo de Capa 4 porque estás  
bloqueando el puerto, Puerto 80, que  
es tráfico web, y el protocolo,  
TCP, que es nuestro protocolo en Capa  
4\.  
