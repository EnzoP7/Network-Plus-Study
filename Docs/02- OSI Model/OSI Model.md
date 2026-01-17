**Concepto Clave**  
 El **modelo OSI (Open Systems Interconnection)** es un **modelo de referencia de 7 capas** creado por **ISO** para **categorizar y explicar cómo funcionan las redes**. No describe exactamente cómo operan las redes modernas (que usan **TCP/IP**), pero es **fundamental para entender, diseñar y solucionar problemas de red** en Network+. Permite analizar fallos capa por capa y estandarizar el comportamiento entre distintos **dispositivos, tecnologías y fabricantes**.

**Capas del modelo OSI (de abajo hacia arriba):**

1. **Física**

2. **Enlace de datos**

3. **Red**

4. **Transporte**

5. **Sesión**

6. **Presentación**

7. **Aplicación**

**Flujo y nombre de los datos (clave de examen):**

* Capas **7–5**: **Datos**

* Capa **4**: **Segmentos**

* Capa **3**: **Paquetes**

* Capa **2**: **Tramas**

* Capa **1**: **Bits**

---

**Analogía del mundo real**  
 Imagina una **empresa de envíos**:

* La **Aplicación** es el cliente que quiere mandar un paquete.

* Las capas intermedias (**Sesión, Presentación, Transporte**) organizan, preparan y aseguran el envío.

* **Red** decide la ruta, **Enlace de datos** prepara el paquete para el transporte local y **Física** es el camión y la carretera.  
   Si algo falla, revisar cada “departamento” (capa) te permite encontrar **exactamente dónde está el problema**.

\-: En esta sección del curso,  
vamos a aprender todo sobre el modelo OSI.  
Tal vez se pregunte qué es el modelo OSI.  
Bueno, OSI significa interconexión de sistemas abiertos.  
El modelo OSI fue desarrollado  
en 1977 por la Organización Internacional  
de Normalización.  
Ahora bien, esta organización se encarga  
de crear diferentes normas, a las que nos referimos como ISO  
y algún número detrás.  
Por ejemplo, si ve ISO 7498, es la norma que hace referencia  
al modelo OSI.  
Ahora, para el examen, no necesitas  
preocuparte de memorizar ningún tipo de número ISO, pero  
sí quiero introducirte en este concepto porque  
todo lo que cubrimos en informática va a estar  
asociado a algún tipo de norma con él.  
Ahora bien, en el caso del modelo de interconexión de sistemas abiertos,  
la mayoría de la gente lo llama simplemente modelo OSI,  
pero a veces también oirás  
referirse a él como pila OSI.  
En cualquier caso, estamos hablando exactamente de lo mismo.  
Ahora, el modelo OSI es una cosa extremadamente importante en  
Network Plus porque es una cosa fundamental que vamos  
a utilizar para discutir todas las piezas  
y partes de nuestras redes.  
De hecho, es tan importante que vas  
a ver algunas preguntas en el examen sobre este  
concepto y cómo se relaciona con otras cosas en nuestras redes.  
El modelo OSI se compone de siete capas diferentes, y  
vamos a hablar de cada una de estas siete capas en los  
próximos siete vídeos, cubriendo una capa por vídeo, porque  
este modelo es así de importante para comprender  
nuestras redes informáticas.  
Ahora, a medida que avanzamos en esta sección del  
curso, nos centraremos principalmente en el dominio  
uno, los conceptos de red, y cubriremos  
exclusivamente todo el objetivo 1\. 1, que establece que debemos ser  
capaces de explicar  
conceptos relacionados con  
la interconexión de sistemas abiertos o modelo de referencia OSI.  
Ahora, las siete capas que componen el modelo OSI son útiles cuando estamos  
tratando de solucionar problemas de una  
red, porque si tenemos un problema  
y pensamos en él desde todas las diferentes capas de  
las siete capas, vamos a ser capaces de  
empezar a identificar exactamente dónde está el problema y entonces  
podremos solucionarlo con mayor precisión.  
Ahora bien, el modelo OSI también se denomina modelo de referencia OSI, y es posible  
que te preguntes ¿qué se entiende por  
modelo de referencia?  
Bueno, un modelo de referencia es simplemente algo que usamos  
para categorizar las funciones  
de una red en una capa en particular, y eso es lo que vamos  
a hacer cuando usemos el modelo OSI durante nuestros esfuerzos  
de resolución de problemas.  
Ahora, cuando empiezas a mirar el modelo OSI en  
profundidad, vas a empezar  
a notar que el modelo OSI en realidad no se alinea limpiamente  
o fácilmente o con precisión con la forma en que nuestras  
redes modernas van a operar.  
Por ejemplo, algunas cosas van a operar en múltiples capas  
del modelo OSI en nuestras redes modernas, especialmente  
cuando hablamos de las tres capas superiores.  
Ahora bien, hay una buena razón por la que el modelo  
OSI no es perfecto de la forma en que operan nuestras  
redes hoy en día, y es porque  
nuestras redes hoy en día operan bajo un modelo conocido  
como el modelo TCP/IP.  
Ahora, para mantener las cosas simples por ahora, sólo recuerde  
que el modelo OSI es un modelo de referencia, y vamos  
a utilizarlo en nuestras operaciones de red y  
solución de problemas porque, de nuevo,  
es muy genérico en la naturaleza y que  
nos va a permitir trabajar  
con cualquier y todos los tipos  
de red que nos encontramos, no sólo la red más comúnmente utilizado  
que utilizamos hoy en día, que es en realidad TCP / IP.  
Ahora bien, una de las ventajas de utilizar un modelo de referencia  
como el modelo OSI es que puede utilizarse de forma equivalente en muchas  
tecnologías, dispositivos y fabricantes diferentes.  
Así, si voy a examinar una determinada tarjeta de red inalámbrica  
para mi ordenador, puedo comparar cómo funciona a través  
de cada una de las siete capas del modelo  
OSI y, a continuación, compararla de forma equivalente  
con la tarjeta de red inalámbrica de otro fabricante.  
Cuando puedes entender las funciones  
que se realizan en cada una de las capas, esto te ayuda  
a comprender mejor el flujo de datos en tu red a través  
de la tarjeta, cómo se comunica y también  
cómo puedes solucionar los problemas.  
Muy bien, ahora que he mencionado  
que hay siete capas del modelo  
OSI varias veces en este video, todavía no te  
he mostrado realmente cuáles  
son esas siete capas.  
Echemos un vistazo a las siete capas del modelo OSI.  
Primero, empezamos por la capa inferior  
y seguimos desde la capa uno hasta la superior, que  
se conoce como capa siete.  
Estas capas son la capa física, la capa de enlace de datos,  
la capa de red, la capa de transporte, la capa de sesión,  
la capa de presentación y la capa de aplicación.  
Ahora, para el examen, tienes que recordar estas siete  
capas y conocerlas en el orden adecuado.  
Hay que conocerlos de abajo  
arriba y de arriba abajo.  
Ahora, para ayudarte con eso, me gusta  
usar una ayuda para la memoria conocida como neumónica.  
Ahora, en el caso del modelo OSI, me gusta  
pensar en mi tipo favorito  
de pizza cuando enumero las cosas de la capa  
inferior a la superior.  
Mi pizza favorita es la de salchichas.  
Así que si quieres recordar las siete capas del modelo OSI, recuerda  
lo que siempre digo sobre la pizza con salchichas.  
Por favor, no tire la pizza de salchicha.  
Al fin y al cabo, creo que la pizza con salchichas es bastante sabrosa y,  
por tanto, no deberíamos desperdiciarla  
tirándola a la basura.  
Ahora, con esta frase, podrás recordar  
las siete capas de abajo arriba.  
Basta con quitar las letras de  
la frase, por favor, no tire la pizza salchicha o P-D-N-T-S-P-A y sustituirlas  
por las palabras físico, enlace de datos, red, transporte,  
sesión, presentación y aplicación.  
Y ahí lo tienes, las siete capas del  
modelo OSI de abajo a arriba, al menos así es como me gusta  
recordarlo, pero puedes usar la nemotecnia  
que quieras.  
A lo largo de los años he oído muchas cosas interesantes  
de mis diferentes alumnos.  
Una vez estaba dando una clase a un grupo de marineros  
de la marina y me dijeron que su dicho era:  
por favor, no le digan nada a la patrulla costera.  
Para los que no lo sepan, las patrullas costeras son básicamente  
como los policías militares de la Marina.  
Así que supongo que no querían tener problemas  
con el capitán de su barco.  
Así que creían en el mantra de, por  
favor, no le digan nada a la patrulla costera.  
Y este tipo de cosas es como decir  
que lo que pasa en Las Vegas se queda en Las Vegas, ¿no?  
Exactamente.  
Ahora bien, otro de mis alumnos me dijo  
que su mnemotecnia favorita era: por  
favor, no enseñes a los alumnos abreviaturas sin sentido.  
Ahora, pensé que esto era un poco gracioso  
porque la abreviatura es exactamente lo que estamos  
tratando de hacer aquí para recordar las siete capas del modelo OSI.  
A mí me parece bien lo que te funcione a ti.  
Recuerda que tienes que memorizar estas siete  
capas antes de hacer el examen,  
porque en el examen te van a hacer preguntas  
sobre ellas.  
Ahora podrías ver algo fácil como ¿cuál  
es la séptima capa del modelo OSI?  
Y en ese caso, elegirías  
la aplicación y listo.  
O puede que te den algo un poco más difícil y  
te digan, ¿en qué capa está la capa de la sesión?  
Y tú dirías, capa cinco.  
Ahora, de nuevo, pueden ser un poco más complejos y preguntarte  
cosas sobre un dispositivo y preguntarte  
¿en qué capa está funcionando ese dispositivo?  
Por ejemplo, un router va a operar en la capa  
tres o capa de red del modelo OSI, pero  
un hub sólo opera en la capa uno porque se considera  
un dispositivo físico y, por tanto,  
trabaja en la capa física del modelo  
OSI.  
Ahora, debido a esto, vamos a cubrir todas y cada  
una de las capas del modelo OSI en esta sección del  
curso, para que puedas aprender qué dispositivos se utilizan  
en qué capa, así como qué protocolos y otra información  
sobre ellos también.  
Muy bien, antes de terminar esta lección, tenemos  
que hablar de una cosa más, y eso es datos porque nuestras  
redes están diseñadas con el propósito de  
hacer que los datos fluyan a través de esas redes.  
Ahora, los datos se mueven a través de las capas  
del modelo OSI, y a medida que lo hacen, su nombre cambia,  
y ya no se llaman datos.  
Así que si oyes la palabra datos, de lo  
que realmente estamos hablando es de cosas en las  
capas cinco, seis y siete del modelo OSI,  
porque las tres capas utilizan el término datos.  
A medida que bajas por  
las capas y pasas de cuatro a tres y  
de dos a una, ese nombre va a cambiar cada vez.  
Ahora, cuando estamos en la capa  
cuatro o la capa de transporte, vamos a llamarlo un segmento.  
Cuando llegamos a la  
capa tres o capa de red, lo llamamos paquete.  
Cuando llegamos a la capa dos o capa de enlace  
de datos, la llamamos trama.  
Y, por último, si operamos en la capa  
uno o física, convertimos los datos en unos y  
ceros y los enviamos a través del medio,  
a lo que nos referimos como bits.  
Ahora bien, esto es algo que también vas a tener  
que memorizar para el examen, pero no te preocupes,  
tengo otra neumónica que te ayudará a recordarlo.  
Y esta es realmente una simple pregunta  
que puedes hacerte a ti mismo.  
Aquí está. ¿Hay gente que teme cumplir años?  
Ya está.  
Creo que es una pregunta válida  
porque, a medida que nos hacemos  
mayores, a veces la gente empieza a temer cumplir años porque  
no quiere mostrar su edad y no quiere  
parecer mayor.  
Pero, de nuevo, sé que esto es realmente una tontería  
neumónica, pero espero que te ayude a recordar  
los cuatro tipos de información a medida que fluyen  
desde los datos a través de esas capas superiores y hacia  
abajo a los niveles inferiores, pasando de datos a segmentos a paquetes, a tramas a bits.  
Muy bien, si usted puede recordar algunas personas miedo  
de cumpleaños, que le dará D-S-P-F-B como su neumónica.  
Y de nuevo, tenemos esos tipos de datos que van desde las capas  
cinco, seis y siete con datos que se mueven hacia abajo a segmentos,  
paquetes, tramas y bits que van desde las capas  
cuatro, tres, dos y una.  
Así que una vez más para el examen.  
Es muy importante entender las siete capas del  
modelo OSI y cómo los datos se mueven hacia arriba  
y hacia abajo a través de esas capas  
a medida que se transmiten los datos  
y se encapsulan y desencapsulan.  
Y de eso es de lo que vamos a hablar.  
Muy bien, al comenzar esta sección, primero  
vamos a dedicar una lección a cada una de las  
diferentes capas del modelo OSI, como ya he dicho.  
Luego vamos a pasar a nuestra cobertura de encapsulación  
y desencapsulación.  
La encapsulación es el proceso de envolver  
los datos con información de protocolo en cada capa del modelo  
OSI a medida que pasan por la pila de red.  
La desencapsulación, por otro lado, es el proceso de eliminar  
esa información de protocolo capa por capa a medida  
que los datos se desencapsulan en el extremo receptor a  
medida que ascienden por el modelo OSI.  
A continuación, voy a demostrar cómo se  
puede utilizar una herramienta de software conocida como Wireshark.  
Ahora, Wireshark es un analizador de protocolos de red que captura  
y muestra los datos a medida que viajan  
de un lado a otro de una red.  
Y esto puede hacerse en tiempo real  
o capturarse y analizarse más tarde.  
Ahora, lo hacemos con fines de inspección, solución  
de problemas y análisis.  
Y en nuestro caso, vamos a utilizar Wireshark para  
analizar una captura de paquetes para que puedas  
ver mejor cómo se descomponen los datos en estas  
diferentes capas del modelo OSI.  
Y por último, al final de la sección, haremos  
un breve cuestionario para ver si has recordado  
lo que has aprendido en esta sección.  
Mientras lo hacemos, también revisaremos tus respuestas para asegurarnos  
de que sabes por qué las respuestas correctas eran correctas  
y las incorrectas eran incorrectas.  
Dicho esto, vamos a empezar con  
las lecciones sobre las siete capas  
del modelo OSI en esta sección del curso.

