**Concepto Clave**  
 La **Capa 7 – Aplicación** proporciona **servicios de red directamente a las aplicaciones del usuario**, permitiendo la **interacción entre el usuario, el sistema operativo y la red**. Aquí operan los **protocolos de alto nivel** que hacen posible servicios como correo, web, archivos y acceso remoto.

---

**Aclaración CRÍTICA para el examen**  
 Cuando OSI habla de **aplicación**, **NO** se refiere a Chrome, Word o Outlook.  
 Se refiere a los **protocolos de red** que esas aplicaciones usan por debajo.

👉 Esto es una trampa clásica de Network+.

---

### **Funciones principales de la Capa 7**

1. **Servicios de aplicación**  
    Son servicios de red reutilizables por múltiples aplicaciones, como:

* Transferencia de archivos

* Correo electrónico

* Navegación web

* Acceso remoto

* Gestión de red

* Procesos cliente–servidor

Estos servicios permiten que el software del usuario se comunique con la red.

---

2. **Publicidad de servicios**  
    Los dispositivos anuncian **qué servicios ofrecen** en la red.

Ejemplos:

* Una **impresora** que anuncia que está disponible

* Un **servidor de archivos** que publica sus recursos

* Servicios gestionados por **Active Directory**

👉 Permite que los dispositivos se descubran automáticamente sin configuración manual.

---

### **Protocolos típicos de la Capa 7 (MUY IMPORTANTE)**

**Correo electrónico**

* **SMTP** – envío de correos

* **POP3** – descarga de correos

* **IMAP** – acceso remoto al buzón

**Web**

* **HTTP**

* **HTTPS**

**Resolución de nombres**

* **DNS**

**Transferencia de archivos**

* **FTP**

* **FTPS**

* **SFTP**

**Acceso remoto**

* **Telnet**

* **SSH**

**Gestión de red**

* **SNMP**

⚠️ Regla directa para el examen:  
 Si ves **protocolos que el usuario “usa”**, casi siempre es **Capa 7**.

---

**Analogía del mundo real**  
 La capa 7 es como el **mostrador de atención al cliente**:

* El usuario pide un servicio (web, mail, archivos)

* El sistema sabe **qué servicio usar** y **cómo solicitarlo**

* Todo lo demás ocurre en capas inferiores

---

**Resumen rápido para tu Word**

* Capa 7 \= **Aplicación**

* Función \= **servicios de red para el usuario**

* No son programas, son **protocolos**

* Ejemplos clave \= **HTTP, HTTPS, DNS, FTP, SMTP, POP3, IMAP, SSH, SNMP**

* Concepto extra \= **publicidad de servicios**

Transcripcion: Por fin lo hemos conseguido.  
Hemos llegado a la capa 7, la capa de aplicación.  
Hemos pasado por siete capas diferentes del modelo  
OSI, empezando por la física, siguiendo  
por el enlace de datos, la red, el transporte, la sesión, la presentación  
y ahora estamos en la aplicación.  
La capa de aplicación va a proporcionar  
todos sus servicios a nivel de aplicación, lo cual  
tiene sentido ya que es la capa de aplicación.  
Pero no quiero que pienses en una aplicación  
como Internet Explorer o Chrome o Word o PowerPoint  
o Notepad.  
Ese no es el tipo de aplicación del que estamos hablando.  
En realidad vamos a hablar  
de aplicaciones de nivel más bajo.  
Cuando hablamos de aplicaciones en el contexto OSI, en realidad nos  
referimos a cosas como la transferencia de archivos  
o la transferencia de red.  
Esta es la capa en la que el usuario se va a comunicar  
con el ordenador y el ordenador puede entonces  
tomar esa información y pasarla a través de la red.  
Se trata de funciones como los servicios de aplicación  
y la publicidad de servicios, de las que hablaremos a lo  
largo de esta breve conferencia.  
Los servicios de aplicación son  
lo que une los componentes que se comunican  
para más de una aplicación de red.  
Si tengo una transferencia y compartición de archivos, correo electrónico,  
acceso remoto, actividades de gestión de red y procesos  
cliente-servidor, todos ellos son  
diferentes tipos de servicios de aplicación.  
Ahora, de nuevo, quiero advertirte.  
Cuando hablo de correo electrónico,  
no me refiero a Microsoft Outlook.  
En cambio, me refiero al protocolo de bajo nivel que utiliza  
el correo electrónico.  
Cosas como POP3 o Post Office Protocol 3, o Internet  
Message Access Protocol, un IMAP, o algo como  
SMTP, el Simple Mail Transfer Protocol, cosas de esta naturaleza.  
Y vamos a hablar de esto a medida que avanzamos a través de  
nuestros puertos y protocolos en una futura lección cuando tengas que memorizar  
los diferentes números de puerto para  
cada uno de estos tres tipos de servicios.  
Ahora, la otra cosa de la que queremos hablar  
es de la publicidad de servicios.  
Aquí es donde las aplicaciones pueden enviar anuncios  
a otros dispositivos de la red, y pueden decir: "Estos son  
los diferentes servicios que ofrezco. Si tienes algo como una impresora que está  
esencialmente gestionada  
por tu directorio activo o un servidor de  
archivos que está gestionado por directorio activo,  
puede hacer esos anuncios por ti.  
Si no es así, sus archivos y sus impresoras  
pueden hacer publicidad por sí mismos.  
Y esa es la idea de un anuncio de servicios.  
Por ejemplo, supongamos que tienes una buena impresora  
inalámbrica en tu red.  
Cada vez que te conectas a la red inalámbrica,  
se queda ahí y la impresora dice: "Eh,  
nuevo dispositivo que no conozco y que se  
acaba de unir a mi red, soy una impresora.  
¿Y adivina qué?  
Puedes utilizarme para imprimir cosas porque soy una impresora. Y eso es lo que hace,  
publicitarse.  
Y todo esto se hace bajo este concepto  
de publicidad de servicio aquí en la capa 7\.  
Ahora, cuando hablamos de capa 7, ¿cuáles son algunos  
ejemplos de cosas de capa 7?  
Se trata de aplicaciones de correo electrónico  
como POP3, IMAP y SMTP.  
Se trataría de aplicaciones de navegación web como HTTP o HTTPS.  
Puede tratarse de DNS, el Servicio de Nombres de Dominio,  
que traduce nuestros nombres a números y  
nuestros números a nombres.  
Pueden ser cosas como Protocolos de Transferencia  
de Archivos como FTP y FTPS y SFTP.  
Podrían ser cosas como el acceso remoto como Telnet  
y SSH y el Protocolo Simple de Gestión de Red o SNMP.  
Todas estas cosas son de capa 7\.  
Y si te parece que acabo  
de soltar un montón de siglas, sé que lo he hecho.  
No te preocupes.  
Vamos a hablar de todos y cada uno de ellos a medida  
que avancemos en las futuras lecciones de este curso.  
Así que sígueme la corriente y, al final,  
te las sabrás todas como la palma de tu mano.  
Vas a saber cuáles son las siglas,  
qué significan y en qué puertos funcionan, porque  
eso también va a ser importante para el examen.  
