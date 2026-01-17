**Concepto Clave**  
 La **Capa 6 – Presentación** se encarga de **formatear y cifrar los datos** para que puedan ser entendidos y protegidos entre sistemas diferentes. Su función principal es asegurar que los datos sean **legibles** y **seguros** antes de llegar a la capa de aplicación.

---

**Funciones clave de la Capa 6 (palabras que caen en el examen)**

* **Formateo de datos**

* **Cifrado / Encriptación**  
   👉 Si ves estas dos palabras, piensa automáticamente en **Capa 6**.

---

### **1\. Formateo de datos**

La capa de presentación define **cómo se representan los datos**, para que distintos dispositivos y sistemas puedan interpretarlos correctamente.

Ejemplos importantes:

* **ASCII**:

  * Representación de texto (ej: la letra **A \= 65**)

* **Unicode / EBCDIC**:

  * Otros estándares de texto

* **Formatos gráficos**:

  * **GIF, JPEG, PNG, SVG, TIF**

* **Formatos de video**:

  * **MP4, MPEG, MOV**

Aunque todo sean **unos y ceros**, el **formato** le dice al sistema si eso es texto, una imagen o un video.

---

### **2\. Lenguajes de formato (muy típico de Network+)**

Los lenguajes de presentación indican **cómo mostrar los datos**:

* **HTML**

* **XML**

* **PHP**

* **JavaScript**

Ejemplo:  
 HTML toma texto ASCII y dice:

* esto va en **negrita**

* esto va subrayado

* este texto va más grande

👉 Eso es **presentación**, no aplicación.

---

### **3\. Cifrado de datos**

La capa 6 también protege la información mediante **encriptación**.

Objetivo:

* Garantizar **confidencialidad**

* Evitar que terceros lean los datos en tránsito o almacenados

Protocolos clave:

* **TLS (Transport Layer Security)**

* **SSL (Secure Sockets Layer)**

Ejemplo clásico:

* El **candado** del navegador web

* Protege usuarios, contraseñas y tarjetas de crédito

👉 Cifrar datos \= **presentarlos de forma ilegible** para cualquiera que no esté autorizado.

---

**Regla mental para el examen Network+**

* **Formato de datos → Capa 6**

* **Cifrado / TLS / SSL → Capa 6**

* **Texto, imágenes, video, representación visual → Capa 6**

---

**Analogía del mundo real**  
 La capa 6 es como un **traductor y una caja fuerte** al mismo tiempo:

* Traduce el mensaje para que todos lo entiendan (**formato**)

* Lo guarda bajo llave para que nadie más lo lea (**cifrado**)

---

**Resumen rápido para tu documento Word**

* Capa 6 \= **Presentación**

* Funciones clave \= **formateo \+ cifrado**

* Ejemplos \= **ASCII, Unicode, HTML, JPEG, MP4, TLS, SSL**

* Enfoque \= **cómo se ve y cómo se protege el dato**

Transcripción: Sexta capa, la capa de presentación.  
Ahora, la capa de presentación  
es responsable de dar formato a los datos  
que se van a intercambiar  
y de protegerlos con el cifrado adecuado.  
Así que cuando pienses en la capa seis, hay un par  
de palabras clave que quiero que recuerdes.  
Formateo y cifrado de datos.  
Cada vez que hablamos de formateo o encriptación de  
datos, quiero que pienses en la capa  
seis, la capa de presentación dentro del modelo OSI.  
Ahora bien, cuando hablo de formatear datos, ¿qué es eso?  
Pues bien, los datos van a ser formateados por un ordenador  
para que tengan compatibilidad entre  
distintos tipos de dispositivos.  
Existen algunas muy comunes  
de las que puede o no haber oído hablar.  
El primero es ASCII, que significa American  
Standard Code for Information Interchange.  
Ahora bien, ASCII es básicamente texto.  
Es lo que dice que la A mayúscula  
está representada por el número 65\.  
En los viejos tiempos de los ordenadores, teníamos ASCII,  
que era un código de ocho bits que  
nos decía exactamente qué era esa letra o ese símbolo,  
y los caracteres ASCII  
lo hacían por nosotros.  
Por ejemplo, el carácter ASCII 40 es el  
signo @ de su correo electrónico.  
Luego tenemos cosas como los gifs, que son pequeñas  
imágenes que bailan y hacen movimiento,  
o tenemos un archivo JPEG, que se utiliza para fotografías  
o un PNG, que se utiliza para imágenes en Internet.  
Todos ellos son distintos tipos de formatos de datos y, en  
función de ese formato, el ordenador sabe cómo  
representarlos en la pantalla cuando  
pasa esos archivos de un lado a otro.  
Al fin y al cabo, todos estos  
formatos de archivo se reducen a una serie  
de unos y ceros en el disco duro de tu ordenador o  
en tu red.  
Ahora bien, cuando hablamos de ASCII,  
en realidad no es más que un lenguaje basado en texto para que lo utilicemos.  
Esto va a garantizar que los datos sean legibles  
por el sistema receptor, ya  
que ahora todos hablamos exactamente el mismo idioma, porque ASCII  
no es el único lenguaje basado en texto que existe.  
Está Unicode y una serie de otros.  
Pero si todos utilizamos ASCII, por ejemplo, eso significa que todos sabemos  
cuál es la estructura de datos adecuada para  
ello y el formato apropiado.  
Esto nos permite negociar la sintaxis de transferencia  
de datos para nuestra capa siete en la capa de aplicación, y vamos  
a hablar de eso en la próxima lección.  
Ahora la siguiente pieza de esta capa,  
de la capa seis es la encriptación.  
Esta es otra de las cosas que la capa  
de presentación va a hacer por nosotros.  
El cifrado se utiliza para codificar los datos en tránsito y  
mantenerlos a salvo de miradas indiscretas.  
Esto nos va a proporcionar confidencialidad de nuestros  
datos mientras cruzan nuestra red y mientras se almacenan.  
Ahora algunos ejemplos de esto será algo como TLS,  
que significa Transport Layer Security, y eso es lo  
que se está utilizando en este  
momento para asegurar los datos entre  
su ordenador y un sitio web como Facebook o Dion Training o Amazon o cualquiera  
de los otros por ahí.  
Si aparece ese pequeño candado junto a su nombre de dominio,  
significa que está utilizando una conexión TLS.  
Esto crea un túnel encriptado para  
que nadie más pueda ver lo que hay dentro, y así no pueden  
ver tu nombre de usuario, tu contraseña y la información  
de tu tarjeta de crédito mientras  
la pasas de un lado a otro.  
¿Cuáles son algunos ejemplos de cosas en la capa seis?  
Bueno, cosas como los lenguajes de scripting  
van a ser una cosa de capa seis porque  
están formateando datos.  
Así que si estamos tratando con HTML o XML o PHP o JavaScript,  
todos ellos le dicen al ASCII basado en texto cómo debe mostrarse de  
manera diferente en la pantalla.  
Por ejemplo, quiero poner esta línea  
en negrita y subrayar esta otra  
y poner esta fuente de tamaño X.  
Este tipo de cosas se pueden controlar  
utilizando un lenguaje de formato como HTML para  
tomar el código ASCII que has escrito y traducirlo  
en algo que se vea mejor en la pantalla.  
También tenemos cosas como el  
texto estándar, y esto sería cosas como ASCII o Unicode o EBCDIC.  
Todas ellas son formas diferentes de mostrar  
texto a partir de esos unos y ceros.  
También tenemos cosas como fotos.  
Tenemos archivos GIF, JPEG, TIF, SVG, PNG  
y de todo tipo.  
Son formas diferentes de representar unos y ceros  
en distintos formatos gráficos.  
También tenemos archivos de película como MP4s y MPEGs y archivos MOV, y todos ellos  
van a aparecer como algún tipo  
de vídeo para nosotros, pero  
todos están hechos de estos unos y ceros  
en un formato particular, y ese  
formato de datos lo convierte en una película  
que puedes ver como este vídeo ahora mismo.  
Todos los ejemplos que te he mostrado  
hasta ahora tienen que ver  
con la presentación de textos, imágenes, fotografías  
o películas.  
Pero también tenemos el ejemplo de los algoritmos  
de cifrado, cosas como TLS y SSL.  
Esto es tomar tus unos y ceros y presentarlos  
de forma diferente, ¿verdad?  
Porque los revuelven  
para que nadie más pueda verlos,  
y asegura esos datos en un formato revuelto.  
Esa es la idea.  
Cuando empieces a tratar con TLS y SSL.  
Así que es un tipo de formato de datos,  
pero no es sólo una presentación clara como  
la que teníamos con un archivo de película o un archivo  
gráfico o un archivo de audio o texto.  
En cambio, cuando empezamos a hablar de encriptación,  
nos centramos en la seguridad de los datos, codificándolos  
y manteniendo alejadas las miradas indiscretas.  
