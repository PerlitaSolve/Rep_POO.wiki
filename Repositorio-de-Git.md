#Creación de repositorio de Git

> Creación de Key
* Entraremos a GitHub, seleccionaremos Setting

![Captura de pantalla 2025-05-14 084212](https://github.com/user-attachments/assets/b93b66a0-525e-412e-9f3a-ab933afe7fac)

* Luego iremos a "SSH and GPG Keys"

![Captura de pantalla 2025-05-14 084255](https://github.com/user-attachments/assets/f89bae7e-076b-4901-b47b-d92a420c8b62)

* Ahora para crear la key, iremos a la consola de Cmder y colocaremos el siguiente código seguido del correo con el que se inicio la cuenta en GitHub:

  ```ssh-keygen -t ed25519 -C "124049201@upq.edu.mx"```

![image](https://github.com/user-attachments/assets/bb0d4596-4e60-4953-9c76-17c1e0f1e131)

* Después de eso, colocaremos el comando ```cd``` para regresar a la carpeta principal y pondremos  el comando 

  ```cd .ssh```

*  Una vez ahí colocaremos el comando ```ll``` para visualizar los documentos creados en ese directorio, podremos observar que hay dos archivos llamados "id_ed25519". Usaremos el de terminación ".pub" (pública), ya que si colocamos el otro, damos acceso a información personal privada.

![image](https://github.com/user-attachments/assets/d2a0b051-af48-4e98-bf7d-cb73492e388b)

*Despues de ello, colocaremos el comando ```cat``` seguido del id sacado anteriormente con terminación ".pub".

  ```cat id_ed25519.pub```

Una vez echo eso, desglozará una serie de números y lletras con terminación en el correo que se nos dio con anterioridad.

![image](https://github.com/user-attachments/assets/ba65a75e-dee4-4619-ab9f-d9aafda1eb92)

Ese lo copiaremos y lo pegaremos en el apartado de key que apareció cuando nos metimos en "SSH and GPG Keys", juntó a un nombre como título.

![image](https://github.com/user-attachments/assets/bc0ccc50-9652-4db6-b008-0bdbbd891458)

> Validar

* Como primer comando que utilizaremos será el 

  ```eval "$(ssh-agent -s)"```
Nos aparecerá un "Agent6 pid" con un número de 4 dígito único

![image](https://github.com/user-attachments/assets/f0f466a3-1586-4cd4-9ec7-7267f9e93d59)

* Posteriormene colocaremos los comandos:

```
ssh-add ~/.ssh/id_ed25519.pub
ssh -T git@github.com
```
Con este último debe aparecer un mensaje de "Successfully authenticated"

![image](https://github.com/user-attachments/assets/8f0dc9e5-65d1-41f6-9a14-95b1cb80bf02)


