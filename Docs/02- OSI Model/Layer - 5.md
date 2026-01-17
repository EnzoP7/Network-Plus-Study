**Concepto Clave**  
 La **Capa 5 – Sesión** se encarga de **crear, mantener y finalizar sesiones de comunicación** entre dispositivos. Una **sesión** es una conversación lógica que se mantiene **separada de otras** para que los datos no se mezclen.

---

**¿Qué es una sesión? (idea central)**  
 Una sesión es como una **conversación privada** dentro de un entorno donde hay muchas conversaciones al mismo tiempo.  
 Sirve para:

* Separar flujos de datos

* Evitar interferencias

* Mantener el orden lógico de las comunicaciones

---

**Funciones principales de la Capa 5**

1. **Establecimiento de sesión**

   * Verifica credenciales del usuario

   * Asigna un **ID de sesión**

   * Negocia parámetros (quién habla primero, qué servicios se usan)

2. 👉 Ambas partes confirman: *“estamos listos para hablar”*.

3. **Mantenimiento de sesión**

   * Transferencia continua de datos ida y vuelta

   * Control de interrupciones

   * Confirmaciones de recepción (a nivel lógico)

4. 👉 Si hay un corte, la sesión puede **reanudarse**.

5. **Finalización (desmontaje) de sesión**

   * Cierre ordenado cuando ambas partes terminan

   * O cierre forzado si una parte **desaparece**

   * Liberación de recursos del sistema

6. 👉 Fundamental para no desperdiciar memoria ni procesos.

---

**Analogía del aula (para fijarlo bien)**

* Sacar a un alumno al pasillo \= **crear una sesión privada**

* Hablar ida y vuelta \= **mantener la sesión**

* Volver al aula o que el alumno se duerma \= **cerrar la sesión**

Esta analogía explica perfecto **por qué existe la capa de sesión**.

---

**Protocolos asociados a la Capa 5 (MUY preguntado en exámenes)**

* **H.323**

  * Establece, mantiene y finaliza **comunicaciones de voz y video**

  * Usado en videollamadas (Skype, FaceTime, etc.)

* **RTP (Real-Time Transport Protocol)**

  * Transporte de **audio y video en tiempo real**

  * Asociado a **streaming bidireccional**

* **NetBIOS**

  * Usado principalmente en **entornos Windows**

  * Compartición de archivos y nombres en red

⚠️ Regla mental para el examen:  
 Si ves **H.323, RTP o NetBIOS → Capa 5**

---

**Punto importante de Network+**  
 La Capa 5 **no tiene dispositivos físicos propios**.  
 Opera principalmente mediante **software y protocolos** que gestionan sesiones.

---

**Resumen rápido para memorizar**

* Capa 5 \= **Sesión**

* Función \= **crear, mantener y cerrar conversaciones**

* Problema que resuelve \= **mezcla de datos**

* Protocolos clave \= **H.323, RTP, NetBIOS**

Transcripción: Capa cinco, la capa de sesión.  
Ahora la capa cinco es nuestra capa de sesión  
y queremos empezar a pensar en lo que es una sesión.  
La forma en que me gusta pensar en una  
sesión es que es una conversación que debe mantenerse  
separada de todas las demás para evitar que se entremezclen los datos.  
Ahora, si piensas en ti mismo en un aula, puede que  
tengamos 20 estudiantes sentados aquí.  
Ahora, si quisiera hacer una pregunta a un alumno, sólo  
los demás podrían escucharla.  
A lo mejor quiero coger a ese alumno  
y vamos a salir al pasillo para que podamos  
tener nuestra propia sesión, nuestra  
propia conversación privada, mientras  
los otros 19 alumnos pueden hablar  
entre ellos y están teniendo su propia  
sesión.  
Así podemos separar estas dos sesiones y cada  
uno de nosotros puede hablar al mismo tiempo  
sin interferir con el otro, yo  
y mi estudiante en el pasillo y todos  
los otros 19 estudiantes sentados de nuevo en el aula.  
Ahora, esa es la idea aquí cuando  
hablamos de la capa de sesión, tenemos  
todo tipo de datos volando alrededor de nuestras  
redes durante todo el día, y mediante el  
establecimiento de estas sesiones,  
podemos separarlos para evitar la mezcla o la contaminación  
cruzada de esos datos.  
Ahora lo que vamos a hacer es crear una sesión.  
Vamos a mantener una  
sesión, y vamos a romper una sesión,  
aquí dentro de la capa de sesión.  
Ahora bien, ¿qué es establecer una sesión?  
Aquí es donde vamos a comprobar nuestras credenciales de  
usuario y vamos a asignar un número a la sesión  
para ayudar a identificarla.  
Es básicamente un número  
aleatorio que nos va a permitir negociar  
servicios para esa sesión con el servidor  
y luego negociar quién va a hablar primero,  
si el servidor o yo.  
Volvamos a nuestra clase.  
Si Johnny me hace una pregunta, me dice:  
"Oiga, profesor Dion. Diré: "¿Sí,  
Johnny? ¿Y adivina  
qué?  
Vamos a empezar a hablar porque  
hemos establecido esa sesión.  
Sé que Johnny quiere hablar conmigo, y  
Johnny sabe que estoy dispuesta a hablar con él.  
Ahora sé quién es él, él sabe quién soy yo y ambos  
sabemos lo que quiere el otro.  
Queremos empezar a hablar.  
En una red informática,  
es un poco más difícil, pero esa  
es realmente la idea que subyace cuando  
empezamos a hablar de una sesión.  
Ahora, lo siguiente que tenemos  
que hacer es mantener esta sesión.  
Aquí es donde vamos a transferir  
datos de un lado a otro de la red, una  
y otra y otra vez.  
Volviendo al ejemplo de mi clase, si Johnny  
me hiciera una pregunta, yo le diría:  
"Sí, adelante, haz la pregunta, Johnny. Y luego Johnny va a hacer  
su pregunta.  
Y en este punto, estamos manteniendo una sesión.  
Así que aquí estamos yendo y viniendo,  
yendo y viniendo donde puedo responder a su pregunta  
y ver si puedo responder a todo lo que tienen para mí, ¿verdad?  
Pues bien, la misma idea ocurre aquí dentro de nuestras redes.  
Ahora que la sesión se ha establecido,  
vamos a enviar todos nuestros datos  
de ida y vuelta una y otra vez.  
Ahora, si tenemos una interrupción en la conexión,  
vamos a tener que restablecer nuestra conexión.  
Así, por ejemplo, podría decir:  
"Lo siento, no te he oído, Johnny.  
"¿Puede repetir su pregunta? De nuevo, mantengo esa  
sesión para que me digan lo que  
quieren decirme y así poder  
responderles.  
Ahora también, voy a acusar recibo de los datos.  
Digo, ¿has entendido mi respuesta, Johnny?  
Y dirán: "Sí, lo hice", o "No, no lo hice". Y si lo hicieron, acusarán  
recibo.  
Si no, me dirán "No, no lo  
he entendido.  
"¿Me lo puedes repetir de otra manera? Pues lo mismo ocurre digitalmente  
con tus redes.  
Y eso nos lleva a la última área, desmontar  
una sesión.  
Así que ahora que la pregunta del alumno ha sido  
respondida en nuestra analogía del aula, le diré:  
"Johnny, ¿responde eso a tu pregunta? Y, con suerte, dirá:  
"Sí, así es. Y en ese momento diré: "Vale,  
vamos a pasar  
a lo siguiente del curso. Y mientras digo esto, vamos a pasar  
a la siguiente pregunta que echa abajo  
la sesión.  
La sesión entre Johnny y yo ha terminado, y  
voy a volver a la enseñanza.  
Y si Johnny tiene otra pregunta,  
tiene que volver a levantar la mano para que yo pueda ir y  
decir: "Vale, Johnny, ¿cuál es tu pregunta? Y empezaremos una nueva  
sesión, ¿verdad?  
Ese sería el final de esa sesión en particular,  
una vez que responda a su pregunta  
y obtenga la confirmación de que la tiene, entonces  
podremos seguir adelante.  
Ahora bien, esto se hace sobre la base de este acuerdo mutuo.  
Una vez que hemos transferido todos los  
datos de ida y vuelta que queríamos,  
vamos a verificar que estoy listo para derribar la sesión.  
Estás listo para que se desmonte la sesión,  
y entonces podemos desmontar esa sesión.  
La otra forma de acabar con una sesión es  
que una de las partes se desconecte y no  
podamos volver a conectarnos a ella.  
Por ejemplo, volvamos al ejemplo de mi clase.  
Johnny me hace una pregunta  
y yo me tiro 30 minutos intentando explicarle  
todo lo posible para responder a su pregunta.  
Y miro hacia arriba y ¿adivina qué?  
Johnny tiene la cabeza apoyada en la mesa  
y se ha quedado dormido.  
Lo aburrí hasta la muerte.  
No hay forma de que yo mantenga esa sesión porque  
él no recibe la información.  
Está completamente dormido, muerto  
de sueño, y ya no escucha.  
Bueno, se ha desconectado de esta conversación  
y, por lo tanto, no puedo volver a entablarla,  
así que voy a dejar de enseñar y pasar a otros  
alumnos que estén despiertos y presten atención  
y tengan preguntas para mí.  
Esa es la idea aquí con la demolición de una sesión.  
Esto puede hacerse de forma mutua, cuando  
ambos hemos terminado la comunicación y decimos:  
"Sí, he terminado".  
"Ya está, nos entendemos", seguimos.  
O la otra parte simplemente desaparece, en cuyo caso, quiero liberar  
mis recursos para poder volver a ayudar  
a otras personas.  
Y eso es lo que yo haría como ordenador.  
Entonces, ¿cuáles son algunos ejemplos de dispositivos o protocolos de capa  
cinco o cosas que deberías asociar con la capa cinco?  
Bueno, los dos grandes son H. 323 y NetBIOS.  
Hablemos de H. 323 primero.  
H. 323 se utiliza para establecer,  
mantener y eliminar conexiones de voz y vídeo.  
Si usas FaceTime o Skype o algo parecido,  
probablemente estés usando  
algo como H. 323\.  
Funcionan a través del protocolo de transporte en tiempo  
real, conocido como RTP.  
Cada vez que veas RTP, quiero que pienses  
en streaming de audio o streaming de vídeo,  
generalmente en un formato  
bidireccional, como una llamada telefónica  
o una sesión FaceTime.  
Guárdatelos en la  
cabeza y te irá muy bien en el  
examen, porque les gusta incluirlos  
y quiero que los veas.  
Ahora, la segunda cosa que mencioné  
es que tenemos algo conocido como NetBIOS.  
En la actualidad, los ordenadores utilizan NetBIOS  
para compartir archivos a través de una red.  
Windows utiliza esto como un método de  
su intercambio de archivos también en el interior.  
Así que lo verán mucho en sus redes.  
Ahora, de nuevo, cuando hablamos de dispositivos de capa cinco,  
en realidad no hay un dispositivo necesariamente,  
pero es más estos protocolos y software.  
Así que si ves algo como H. 323, RTP o NetBIOS, quiero  
que recuerdes que todos estos son  
problemas de capa cinco.  
