TAREA 1

1.Genera un par de claves (pública y privada). ¿En que directorio se guarda las claves de un usuario?

Las claves se almacenan en el siguiente directorio:

![image](https://github.com/rcarper023/Seguridad/assets/146191521/d0ad1077-8173-4073-9e6d-8c467f60f73a)

2.Lista las claves públicas que tienes en tu almacén de claves. Explica los distintos datos que nos muestra. ¿Cómo deberías haber generado las claves para indicar, por ejemplo, que tenga un 1 mes de validez?

Aquí muestro las claves que tengo:

![image](https://github.com/rcarper023/Seguridad/assets/146191521/d1972887-d915-4a14-9e34-988198c26bd2)

Para indicar que tenga 1 mes de caducidad cuando ejecutamos el comando gpg –full-gen-key nos saldrá una opción que es especificar el periodo de validez. Tendremos que pulsar la tecla m para ejecutar esa opción.

![image](https://github.com/rcarper023/Seguridad/assets/146191521/ceee95c2-6fdd-4df7-b0f8-da9a2631f8c8)

3.Lista las claves privadas de tu almacén de claves.

![image](https://github.com/rcarper023/Seguridad/assets/146191521/26190c29-a116-4797-ad20-67291eab96a9)

TAREA 2

1.Exporta tu clave pública en formato ASCII y guardalo en un
archivo nombre_apellido.asc y envíalo al compañero con el que vas a hacer esta práctica.

Para importar la clave pública en formato ASCII ejecutamos el siguiente comando:

![image](https://github.com/rcarper023/Seguridad/assets/146191521/0af3827e-42c0-4e7e-a3b6-c2e4dee1cce1)
![image](https://github.com/rcarper023/Seguridad/assets/146191521/d0557b3a-1907-4810-b9bd-34c28b15c14f)

2.Importa las claves públicas recibidas de vuestro compañero.

He recibido la clave de Javier Ponce.

![image](https://github.com/rcarper023/Seguridad/assets/146191521/d979bce1-3d4e-408c-8516-2274dfa9987f)

Para importar la clave de Javi vamos a usar el siguiente comando:

![image](https://github.com/rcarper023/Seguridad/assets/146191521/931fb683-3327-4218-9b74-04cc6d7c1b00)

3.Comprueba que las claves se han incluido correctamente en vuestro keyring.

![image](https://github.com/rcarper023/Seguridad/assets/146191521/b159bd00-1d62-4f51-bd53-afedd7b5146f)

TAREA 3

1.Cifraremos un archivo cualquiera y lo remitiremos por email a uno de nuestros compañeros que nos proporcionó su clave pública.

He cifrado un fichero practica4.pdf y se lo he enviado a Javier Ponce.

![image](https://github.com/rcarper023/Seguridad/assets/146191521/67e4e811-2160-4f6d-a717-655d7466e3cc)

2.Nuestro compañero, a su vez, nos remitirá un archivo cifrado para que nosotros lo descifremos.

He recibido el fichero cifrado de mi compañero Javier Ponce “Ejemplo1.pdf.gpg”

![image](https://github.com/rcarper023/Seguridad/assets/146191521/813c57fd-5cdf-447c-a6f5-032a5b366133)

Desciframos el fichero con gpg -d ejemplo1.pdf.gpg

![image](https://github.com/rcarper023/Seguridad/assets/146191521/3b70ae9e-ba27-44fa-a2f0-a5a49b5aec27)

3.Tanto nosotros como nuestro compañero comprobaremos que hemos podido descifrar los mensajes recibidos respectivamente.
4.Por último, enviaremos el documento cifrado a alguien que no estaba en la lista de destinatarios y comprobaremos que este usuario no podrá descifrar este archivo.
5.Para terminar, indica los comandos necesarios para borrar las claves públicas y privadas que posees.

Para eliminar las claves públicas y privadas usaremos los siguientes comandos:
Para la clave privada: gpg –delete-secret-key “Rafael Carrasco Peralta”
Para la clave privada: gpg –delete -key “Rafael Carrasco Peralta”


TAREA 4

1.Genera la clave de revocación de tu clave pública para utilizarla en caso  de que haya problemas.

Para ejecutar la revocación de nuestra clave usaremos el siguiente comando:
Gpg –gen-revoke C1D99FC7F2DC107D134D9FD081DBDA49CA6B5574

Una vez ejecutamos el comando nos pedirá que si queremos hacer un revoke, lo que le diremos que si.

Nos pedirá una razón de porque queremos hacer el revoke, pulsaremos 0

Por último nos pedirá una descripción la cual le diremos “Práctica Revoke” y le diremos que si, que todo está bien.

![image](https://github.com/rcarper023/Seguridad/assets/146191521/ff16c212-c6da-4c2d-a541-d92fcd346199)

Nos pedirá la contraseña

![image](https://github.com/rcarper023/Seguridad/assets/146191521/dd6d96a1-2055-4c0a-b9f5-908ffe7556c5)

Aquí ya tenemos el revoke creado…

![image](https://github.com/rcarper023/Seguridad/assets/146191521/d78f1ccc-e562-4fe5-bf21-f87e787a95b6)

2.Exporta tu clave pública al servidor pgp.rediris.es

No he conseguido mandar la clave a rediris… Por lo que he usado gnupg.net..

![image](https://github.com/rcarper023/Seguridad/assets/146191521/ca670c77-5862-4e16-8d98-d7c8e7ecdf3a)

3.Borra la clave pública de alguno de tus compañeros de clase e impórtala ahora del servidor público de rediris.

Borramos con el comando gpg –delete-key

![image](https://github.com/rcarper023/Seguridad/assets/146191521/83aba81a-ea3e-4bb8-bcb3-9797999da823)

Importamos nuevamente la firma de mi compañero Javier

![image](https://github.com/rcarper023/Seguridad/assets/146191521/09af7ad0-4d04-4979-80a1-ea6af7c1261c)

TAREA 5

1.Genera un par de claves (pública y privada).

![image](https://github.com/rcarper023/Seguridad/assets/146191521/497a3709-a4e6-4fa6-8de3-84e5ab24b7fe)

![image](https://github.com/rcarper023/Seguridad/assets/146191521/f42d8165-8277-495e-bdb1-3e8e2b70fd8b)

2.Envía tu clave pública a un compañero.

Mi clave pública se la he enviado a Javier Ponce.

3.Utilizando la clave pública cifra un fichero de texto y envíalo a tu compañero.

Creo un fichero..

![image](https://github.com/rcarper023/Seguridad/assets/146191521/9806d6d1-88f0-40fb-9220-63bce5098ad3)

Cifro el fichero..

![image](https://github.com/rcarper023/Seguridad/assets/146191521/8425b7e9-6f43-463a-bd5a-95b23abec3e7)

4.	Tu compañero te ha mandado un fichero cifrado, muestra el proceso para el descifrado.

He recibido el fichero encriptado y la clave pública de mi compañero Javier Ponce y he ejecutado el comando correctamente… pero no me desencripta el fichero.

![image](https://github.com/rcarper023/Seguridad/assets/146191521/5ce75bc7-cf85-4bae-863e-22ba744ffb31)
