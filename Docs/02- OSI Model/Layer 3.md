**Concepto Clave**  
 La **capa 3 – Red** se encarga del **enrutamiento**: decidir **por dónde viajan los datos** a través de una o varias redes usando **direcciones lógicas**, principalmente **direcciones IP**. Aquí los datos se llaman **paquetes**.

---

## **Qué hace la capa 3 (lo que sí o sí entra en el examen)**

### **1️⃣ Direccionamiento lógico**

* Usa **IP** (principalmente **IPv4** e **IPv6**).

* A diferencia de la MAC (capa 2), la IP **no identifica al hardware**, sino **la ubicación lógica** en la red.

* Ejemplo IPv4: `172.16.254.1`

  * Notación: **octetos con puntos**.

* IP es el protocolo dominante; otros como **AppleTalk** o **IPX** son históricos.

---

### **2️⃣ Enrutamiento (packet switching)**

* Los datos se **dividen en paquetes**.

* Cada paquete puede tomar **rutas distintas** para llegar al mismo destino.

* **No importa el camino**, importa que **llegue**.

📬 **Analogía clave (muy buena para memorizar):**  
 Enviar paquetes es como mandar cartas por correo:  
 cada carta puede recorrer un camino distinto, pero todas llegan a la misma dirección.

👉 Esto es **conmutación de paquetes** (la más usada hoy).

---

### **3️⃣ Tipos de conmutación (importante entender, no memorizar de memoria)**

| Tipo | Idea clave | Ejemplo |
| ----- | ----- | ----- |
| **Conmutación de paquetes** | Paquetes independientes | Internet |
| **Conmutación de circuitos** | Ruta dedicada durante toda la sesión | Llamada telefónica |
| **Conmutación de mensajes** | Almacenar y reenviar | Email antiguo |

✔️ **En la práctica y en el examen:**  
 👉 **Internet \= conmutación de paquetes**

---

### **4️⃣ Descubrimiento y selección de rutas**

* Los **routers** mantienen una **tabla de enrutamiento**.

* Deciden la mejor ruta según:

  * distancia

  * velocidad

  * congestión

  * métricas del protocolo

📍 Tipos de rutas:

* **Estáticas** (configuradas a mano)

* **Dinámicas** (usando protocolos como **RIP, OSPF, EIGRP**)

🧭 **Analogía GPS:**  
 Igual que Google Maps elige la mejor ruta según tráfico, los routers hablan entre sí y eligen el mejor camino.

---

### **5️⃣ Servicios de conexión en capa 3**

* **Control de flujo** (no saturar al receptor).

* **Numeración y secuenciación de paquetes**.

* **Reordenación de paquetes** si llegan desordenados.

👉 Gracias a esto, aunque los paquetes lleguen fuera de orden, el receptor los **reconstruye correctamente**.

---

### **6️⃣ ICMP (Internet Control Message Protocol)**

* Protocolo de **diagnóstico**, no de usuario final.

* Herramientas clave:

  * **ping** → verifica conectividad

  * **traceroute** → muestra el camino que siguen los paquetes

🛠️ **Para el examen:**  
 👉 ICMP \= **capa 3**  
 👉 ping y traceroute usan ICMP

---

## **Dispositivos y protocolos de capa 3 (memorizar)**

### **📦 Dispositivos**

* **Router** ✅

* **Switch multicapa (Layer 3 switch)** ✅

⚠️ Ojo con esto en el examen:

* **Switch común → capa 2**

* **Switch multicapa → capa 3**

---

### **📜 Protocolos**

* **IPv4**

* **IPv6**

* **ICMP**

---

## **Resumen ultra corto (para repasar antes del examen)**

* **Capa 3 \= enrutamiento**

* **Direcciones IP**

* **Paquetes**

* **Routers**

* **ICMP (ping, traceroute)**

* **Decide el mejor camino, no el más corto siempre**

Transcripcion: Instructor: Ahora que estamos en la capa  
de red, nos ocupamos del enrutamiento.  
La capa tres trata de cómo vamos a reenviar el tráfico, lo  
que denominamos enrutamiento, utilizando direcciones lógicas.  
Por ejemplo, tu ordenador tiene una dirección  
IP, y esa dirección IP va a ser una dirección IPv4  
o una IPv6, o ambas.  
Ahora bien, ambos se consideran protocolos de capa tres.  
Y vamos a hablar más de ellos  
a medida que avancemos en este curso.  
Ahora, la otra cosa que vamos a tratar aquí es  
el direccionamiento lógico.  
He mencionado que IPv4 e IPv6 son dos tipos de direcciones  
lógicas, pero no son los únicos esquemas  
de direccionamiento lógico que existen.  
Simplemente son los más comunes y los más populares hoy en día.  
Ahora, también vamos a ocuparnos  
de lo que se conoce como conmutación.  
Y aquí, cuando hablamos de conmutación,  
en realidad estamos hablando de conmutación de capa tres,  
que se llama enrutamiento.  
Ahora, sé que esto se confunde porque  
están utilizando el término conmutación  
para referirse a la función de enrutamiento, y  
cuando hablamos de conmutadores, los dispositivos  
que son dispositivos de capa dos.  
Así que tienes que tener esto claro en tu cabeza.  
Los conmutadores, el dispositivo físico, son de capa dos.  
Conmutación es otro término para enrutamiento,  
que es cómo transferimos cosas  
en la capa de red, la capa tres.  
Ahora, mientras hablamos de todo  
esto, otra cosa que surge es  
cómo vamos a hacer el descubrimiento y selección de rutas.  
Básicamente, eso significa:  
¿cómo sé en qué dirección quiero que vaya el tráfico?  
Vamos a hablar un poco más sobre esto también a medida  
que avancemos en esta lección, porque  
vamos a hablar sobre los servicios de conexión, y la utilización  
del ancho de banda, y las estrategias de multiplexación.  
Todo esto se encuentra en la capa tres del modelo OC.  
Así que para empezar a profundizar en estos conceptos,  
empecemos por las direcciones lógicas.  
A lo largo de los años se han utilizado muchos protocolos  
de enrutamiento diferentes.  
En los años 80 y 90, existía AppleTalk  
para los ordenadores Apple.  
Y si utilizabas un ordenador de red Windows o Novell,  
es posible que usaras IPX, que  
era el Internetwork Packet Exchange.  
Ahora, ninguno de estos dos son importantes  
para la certificación Network \+, pero es algo  
que quiero mencionar porque es posible  
que escuche estos términos.  
En realidad, lo que ocurrió fue que ambas fueron eliminadas  
por el protocolo de Internet, conocido como IP.  
Se convirtió en el protocolo común  
que todo el mundo utiliza en todas las redes.  
Y, por tanto, ya no necesitábamos  
AppleTalk ni IPX.  
Pero la cuestión es que, en la capa tres, no se trata sólo de IP.  
Hay otros protocolos  
que se pueden utilizar en la capa tres.  
IP es sólo la más común.  
Ahora, algunos de ellos todavía existen  
en algunos sistemas heredados,  
lo que significa sistemas antiguos en alguna red corporativa,  
pero el protocolo de enrutamiento de Internet que utilizamos  
y el Internet que tienes en  
casa y la red que tienes en casa se va a conocer como IP.  
IP se presenta en dos variantes, como  
he dicho antes, IPv4 e IPv6.  
Ahora, si usted mira en la pantalla  
aquí, hay un ejemplo de una dirección IP.  
Está escrito como 172\. 16\. 254\. 1\.  
Ahora vamos a ver más sobre las direcciones  
IP en una lección separada mientras profundizamos en el enrutamiento más adelante.  
De momento, quiero  
que pienses en una dirección IP cada vez  
que veas un número parecido a éste.  
Habrá cuatro grupos de números separados por puntos.  
Esto se denomina notación de octetos con puntos.  
Y este es el aspecto que tendrá una dirección IPv4.  
Ahora bien, ¿cómo debemos reenviar o encaminar los datos a  
través de nuestras redes?  
Esta es realmente la gran pregunta de la capa tres.  
Y hay tres formas principales de hacerlo.  
Puede utilizar la conmutación de paquetes, la conmutación de circuitos  
o la conmutación de mensajes.  
El más utilizado en la red es el encaminamiento,  
también conocido como  
conmutación de paquetes.  
Los datos se dividen en paquetes  
y cada uno de ellos se reenvía en  
función de su dirección IP.  
Ahora, cuando pienso en el enrutamiento,  
me gusta pensar en esto como si fuera a escribir una carta y enviársela  
a mi madre.  
Digamos que meto esa carta en un sobre,  
y en el exterior del sobre voy a escribir  
la dirección de mi madre.  
Puse su ciudad, su estado y el código postal.  
Ahora lo pongo en el buzón  
y el cartero lo llevará a un lugar central.  
Aquí van a averiguar a qué estado va.  
Y luego lo enviarán a la oficina de correos de ese estado.  
Una vez en ese estado, bajará aún más.  
Y van a bajar a la oficina de correos de la ciudad.  
Y luego, desde esa oficina de correos de la ciudad,  
mirarán dónde está la dirección de la calle,  
la llevarán a la calle correcta  
y, finalmente, la llevarán a su casa en esa calle.  
El mismo concepto funciona con las direcciones IP.  
Y esa es la idea aquí.  
Va a seguir yendo y cambiando ese paquete  
de un lugar a otro hasta que llegue a su destino final, en  
el caso de mi sobre a la dirección de mi madre.  
Así es como nos va  
a funcionar la conmutación de paquetes.  
Cada vez que envío una carta, puede tomar  
un camino diferente para llegar hasta allí.  
Y realmente no me importa qué ruta  
tome mientras llegue a su destino final.  
Lo mismo ocurre con nuestros paquetes en la red.  
Sin embargo, cuando hablo de conmutación de circuitos,  
es cuando queremos tener la misma ruta todas y cada  
una de las veces.  
Vamos a obtener un enlace de comunicación dedicado que  
se establece entre nuestros dos dispositivos.  
Y si descuelgo el teléfono para hacer una llamada,  
en realidad voy a hacer una conexión virtual desde mi teléfono  
al teléfono del otro receptor en el otro extremo.  
Si descuelgo el teléfono para llamarte,  
se establecerá una conexión temporal  
entre mi teléfono y el tuyo, y todos los datos que vayamos  
intercambiando recorrerán el mismo  
camino para llegar de mí a ti.  
Durante todo el tiempo que dure esta conversación,  
eso es lo que va a pasar.  
Eso es lo que llamamos una conexión de conmutación de circuitos,  
que es diferente de la conexión de conmutación de paquetes  
de usar un sobre donde no  
nos importa a dónde van todos esos sobres, siempre  
y cuando lleguen al lugar correcto al final.  
Ahora, cuando colguemos el teléfono y vayamos  
a hacer otra llamada, podría tomar  
un camino diferente.  
Y eso está bien.  
Pero para toda la sesión de nuestra llamada telefónica,  
queremos el mismo camino.  
Y eso es lo que nos permite hacer la conmutación de circuitos.  
Ahora, el tercer tipo de conmutación que tenemos se conoce  
como conmutación de mensajes.  
Y con la conmutación de mensajes,  
aquí es donde todos los datos se dividen en mensajes.  
En esto se parecen a la conmutación de paquetes, pero  
los mensajes pueden almacenarse y reenviarse de forma más parecida  
al correo electrónico.  
Así que si volvemos al ejemplo de mi correo, puede  
que llegue al estado de mi madre, pero  
la oficina de correos está cerrada porque es domingo.  
Así que lo que pasa  
es que tiran todos esos sobres al suelo.  
Ahora, va a estar retenido  
allí hasta que abran de nuevo el lunes  
y alguien podrá recogerlo,  
averiguar dónde va y empujarlo.  
Esto es lo que sucede cuando  
se trata de conmutación de mensajes, porque  
tiene esta capacidad de almacenamiento y reenvío.  
Si sólo utilizáramos la conmutación de paquetes,  
lo que acabaría ocurriendo es que si llegara  
a la oficina de correos y ésta estuviera  
cerrada, el sobre se destruiría y nadie lo  
vería jamás.  
Eso es malo si queremos  
asegurarnos de que los datos van a llegar a su destino.  
Y por eso el cambio de mensajes puede sernos muy útil.  
Ahora bien, casi todas nuestras redes de hoy  
en día y las que tú utilizas van a utilizar conmutación  
de paquetes.  
Y la razón es que tenemos otros métodos que comprobarán  
si algo no está llegando  
al extremo distante.  
Y se reenviará por otro camino hasta  
que finalmente llegue.  
Así que, a menos  
que se trate de grandes redes backend, no  
se verá nada parecido a la conmutación  
de circuitos o de mensajes en las redes cotidianas.  
Tu red doméstica, la de mi pequeña oficina y la mayor  
parte de Internet funcionan con conmutación  
de paquetes.  
Ahora, lo segundo de lo que tenemos que hablar es  
del descubrimiento y selección de rutas.  
¿Cómo vamos a decidir qué camino vamos a tomar  
para enviar ese mensaje?  
Bueno, los routers van a mantener una tabla de enrutamiento  
para que puedan entender cómo reenviar un  
paquete basado en la IP de destino de donde quiere llegar.  
Hay muchas formas de hacerlo.  
Y pueden hacerlo como una ruta estática  
o como una ruta asignada dinámicamente utilizando  
un protocolo de enrutamiento como RIP, OSPF, EIGRP y muchos otros.  
Ahora, vamos a hablar de muchos de ellos  
más adelante en este curso.  
Así que no vamos a hablar  
específicamente de cómo funciona en este momento.  
Vamos a dejarlo a un lado, pero quiero  
que recuerdes que los  
protocolos de enrutamiento nos ayudan a decidir  
cómo van a fluir los datos por la red y cómo van a  
comunicar esa información los routers.  
Por ahora, utilicemos el ejemplo de la pantalla  
para hacernos una idea muy básica de cómo funciona el enrutamiento.  
Digamos que estoy sentado en el enrutador número cinco  
en la esquina inferior derecha y quiero  
llegar al enrutador número uno.  
Bueno, ¿cómo debo hacerlo?  
Puedo ir de cinco a cuatro a uno, y eso funcionaría.  
Pero también puedo pasar de cinco a cuatro a tres a dos a uno, y eso  
también funcionaría.  
Entonces, ¿cómo sé cuál es el mejor  
camino a seguir?  
Bueno, si acabo utilizando un protocolo dinámico, todos  
estos routers hablan continuamente entre  
sí todo el tiempo, y  
se dicen unos a otros qué camino saben seguir  
para llegar a otros routers  
y cuál es la ruta mejor y más rápida.  
Así que si piensas en esto como en las  
calles, cuando tecleas en tu GPS que  
quieres ir del punto A al punto B para llegar  
a la tienda de comestibles, puede  
llevarte tres o cuatro caminos diferentes dependiendo  
de la hora del día, el tráfico, la congestión y una serie de otros  
factores.  
Los routers hacen exactamente lo mismo.  
Todos hablan entre sí y se  
dicen: "Oye, tengo una forma mejor de que  
llegues del punto A al punto B porque  
hay demasiado tráfico en esta dirección.  
Así que deberías ir y tomar esta otra ruta en su lugar. Esa es la idea con el descubrimiento  
de rutas y la selección de rutas.  
Ahora, lo siguiente de lo que tenemos que hablar  
es de los servicios de conexión.  
Y los servicios de conexión van a aumentar nuestros  
servicios de conexión de capa dos de los que  
hemos hablado anteriormente y nos  
proporcionarán una fiabilidad adicional.  
Una vez más, vamos a tener un poco más de control de flujo añadido aquí.  
Y esto va a impedir que el emisor  
envíe datos más rápido de lo que el receptor puede recibirlos.  
Una vez más, esa es la forma en que tenemos el control de flujo  
allí, por lo que puede  
decir: "Hey, hey, hey, más despacio.  
Me estás enviando demasiados datos"  
o "Acelera, puedo aguantar más". Estoy listo para más. También tenemos esta cosa  
llamada reordenación de paquetes.  
La reordenación de paquetes es muy importante  
porque nos permite tomar un gran volumen de datos,  
dividirlo en pequeños paquetes y  
enviarlos en distintas direcciones hasta su destino  
final.  
Ahora, el problema es  
que a veces estos paquetes van a llegar  
al destino en el orden equivocado.  
Así que la reordenación de paquetes les permite obtener todos  
estos datos en el destino final, en el receptor, y  
pueden decir: "Vale,  
tengo el paquete uno, el paquete cinco, el paquete dos, el paquete cuatro  
y el paquete tres".  
y luego voy a ponerlos en el orden correcto.  
Uno, dos, tres, cuatro, cinco,  
y luego puedo volver a poner esos datos en lo que es.  
Y ahora tengo todos los datos juntos. La ventaja es que, gracias al encaminamiento,  
cada paquete está numerado y secuenciado,  
por lo que incluso si llegan al otro extremo  
desordenados, podemos volver a colocarlos  
en el orden correcto y leerlos como  
un mensaje coherente.  
Lo siguiente de lo que tenemos  
que hablar aquí en la capa tres se conoce como ICMP,  
o Protocolo de Mensajes de Control de Internet.  
ICMP se utiliza para enviar  
mensajes e información operativa a un destino IP.  
El más utilizado se conoce como ping, P-I-N-G.  
Y vamos a hablar específicamente de esa herramienta  
en nuestra conferencia de solución de problemas.  
Como se puede ver en este ejemplo, podemos  
enviar un solo paquete como una prueba de ejemplo. com.  
Y cuando vuelva, podremos  
decir si el sitio está activo o inactivo.  
Esto es lo que hace ping.  
Envía un paquete y nos  
dice si ha sido recibido o no por el extremo distante  
y cuánto tiempo ha tardado.  
En este caso, nos  
respondieron cinco veces diferentes indicando  
que estaba en marcha y que podíamos  
llegar a ese extremo lejano.  
No se trata de una herramienta que utilicen habitualmente  
las aplicaciones de usuario final, pero  
nosotros, como administradores, la utilizamos para  
solucionar los problemas de nuestra red y averiguar  
lo que está activo, lo que está inactivo  
y lo que no funciona.  
Una vez más, el más comúnmente utilizado aquí va a ser ping, pero hay  
otra variación de la misma conocida como traceroute, que traza  
la ruta que un paquete toma a través de la red y  
le dice a cada uno de los  
routers en el camino a medida que avanza, esencialmente  
haciendo una gran serie de  
pings a través de todos y cada uno de los routers para  
que pueda averiguar qué rutas  
estamos arriba y qué rutas estamos abajo.  
¿Cuáles son los ejemplos de dispositivos de capa 3 que  
debemos recordar para el examen?  
Los dos primeros son los routers  
y los conmutadores multicapa.  
El router se parece a este icono de aquí.  
Puedes ver que está en la pantalla.  
Es un círculo con cuatro flechas.  
Y esta es una representación del aspecto  
de un router en un diagrama lógico.  
Ahora, un switch multicapa funciona como un switch normal y  
nuestro router combinados.  
Así que tiene las características de un conmutador de  
capa dos y un router de capa tres en un único dispositivo, por  
lo que se considera un dispositivo de capa tres.  
De nuevo, para el examen, recuerda  
que un switch es siempre un dispositivo de capa dos a menos  
que te digan específicamente que  
es un switch multicapa.  
Si se trata de un conmutador multicapa,  
se considerará un dispositivo de capa tres.  
Ahora, algunas otras cosas que tenemos  
va a ser cosas como IPv4 e IPv6.  
Ambos son protocolos de capa 3\.  
También tenemos ICMP, el Protocolo de Mensajes de Control de Internet, del que  
acabamos de hablar y que se utiliza en la resolución de problemas.  
Todos ellos se encuentran en la capa tres.  
El mejor para recordar es IP y routers, porque  
estos van a ser los más comunes que  
vas a ver en la prueba A si te piden  
ejemplos de un dispositivo de capa tres.  
