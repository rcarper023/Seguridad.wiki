1.	Crea un documento de texto con cualquier editor o utiliza uno del que
dispongas.

Creamos el fichero con sudo touch rafa.txt


![image](https://github.com/rcarper023/Seguridad/assets/146191521/34db6554-7298-43b3-9ddc-5a4e820c4a8e)

 
2.	Cifra este documento con alguna contraseña acordada con el compañero de al lado.

Con el comando gpg -c rafa.txt ciframos el fichero con contraseña.
Le pondré rafa de contraseña
 
![image](https://github.com/rcarper023/Seguridad/assets/146191521/481a5422-7715-4709-a006-32c473541d16)


El siguiente mensaje me indica que la contraseña es débil.

![image](https://github.com/rcarper023/Seguridad/assets/146191521/03a780bc-3f86-45d2-b6b6-cb568c0c5208)

 

3.	Haz llegar por algún medio al compañero de al lado el documento que acabas de cifrar.
Le paso a mi compañero el fichero mediante ssh
 
![image](https://github.com/rcarper023/Seguridad/assets/146191521/50d43d68-1734-4313-be0f-469ddf9d331d)


4.	Descifra el documento que te ha hecho llegar tu compañero de al lado.
Al intentar abrir el documento me sale encriptado.
 
![image](https://github.com/rcarper023/Seguridad/assets/146191521/c001435f-5016-4f8f-bd2d-1d46fdb01c14)


Para desencriptar usaremos el siguiente comando gpg -d rafa.txt.gpg
Una vez ejecutemos el comando saldrá la siguiente ventana pidiéndonos la contraseña:
 
 
![image](https://github.com/rcarper023/Seguridad/assets/146191521/f1c963dc-b679-4822-b342-08f79e5fae89)

![image](https://github.com/rcarper023/Seguridad/assets/146191521/0f190ff1-b72e-4b7e-a59a-84e6545387e7)



5.¿Con qué algoritmo se ha cifrado el fichero? Vuelve a cifrar el fichero usando el algoritmo AES256. ¿Puedes hacer permanente esta configuración?
Con el siguiente comando vemos toda la información de encriptado.

![image](https://github.com/rcarper023/Seguridad/assets/146191521/060279de-641c-4e82-801e-4da48896ed60)

 

6.Instala gpg en windows ([Gpg4win](https://gnupg.org/download/)), repite el ejercicio en Windows. Puedes encriptar un mensaje en linux y desencriptarlo en windows y al contrario.
Después de instala gpg4win introducimos el fichero para cifrarlo en Windows
 
![image](https://github.com/rcarper023/Seguridad/assets/146191521/aa3adfa8-a950-4707-8e9a-911b72396efc)



Transferimos el archivo a una máquina Linux.
Volvemos a usar el comando gpg -d y ponemos la contraseña:
 
 
![image](https://github.com/rcarper023/Seguridad/assets/146191521/6b68ea0a-3fe3-49e6-883d-0c8a8bd37c45)

![image](https://github.com/rcarper023/Seguridad/assets/146191521/38b4d36d-a215-4375-94b2-d4dfb2a54155)



7.	openssl es otra herramienta que nos permite cifrar mensajes de forma simétrica, investiga como se realiza este ejercicio utilizando esta herramienta.

Creamos un fichero:
 
![image](https://github.com/rcarper023/Seguridad/assets/146191521/9d1e9dbf-b7bb-42ca-b0e6-c6ba7a04e9a9)


Para encriptar con ssl usaremos el siguiente comando:

![image](https://github.com/rcarper023/Seguridad/assets/146191521/6cd47109-8913-4051-8d2c-48960ad57324)

 
Nos pedirá la contraseña y finalmente se encriptará:

![image](https://github.com/rcarper023/Seguridad/assets/146191521/50425b82-9c61-413f-88c6-bd00a3c7f23a)

 

Para desencriptar usaremos lo siguiente:

![image](https://github.com/rcarper023/Seguridad/assets/146191521/c720ed3e-f9c0-4182-9e55-13961e77c7c7)
 

Con opens enc -d desciframos el fichero en otro con extensión .txt