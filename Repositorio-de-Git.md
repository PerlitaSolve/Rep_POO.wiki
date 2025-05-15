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
Con este último debe aparecer un mensaje de "Successfully authenticated", esto para verificar conexión, se le pone *yes*

![image](https://github.com/user-attachments/assets/8f0dc9e5-65d1-41f6-9a14-95b1cb80bf02)

> Verificación 
* A continuación pondremos el comando 

``` git log```

Este nos permitirá visualizar las ultimas acciones realizadas en esa cuenta

![image](https://github.com/user-attachments/assets/4e2d5391-23a7-40ec-aee8-d21be36a0fb3)

> Estatus
* Con el comando 

``` git status -s```

![image](https://github.com/user-attachments/assets/1ecb12e5-81db-44fb-8036-58e46142692a)

Podremos ver el estatus de lo que se ah realizado con anterioridad, este debe de aparecer vacío pero en caso contrario colocaremos los siguientes comandos:

      1. ```git .add```
        Con este podremos cambiar esas letritas rojas por verdes, para poder esconder 
        esos documento o cambios hechos previamente y podrás verificarlo cuando vuelvas 
        poner el comando de ```git status -s```
        
![image](https://github.com/user-attachments/assets/9f2008d6-1887-419b-ac8b-7926d3c2caad)

    2. ```git commit -m "mod"```
       Ahora si, con este podrás esconder esos documento sin borrar ninguno

![image](https://github.com/user-attachments/assets/8e6dd9eb-0523-48be-9a04-e30b458d865a)

   3. Y cuando vuelvas a colocar el comando ```git status -s``` deberá aparecer vacío

![image](https://github.com/user-attachments/assets/891dcab3-c745-4802-8db0-a84619461181)

> Creación de repositorio

* Iremos a nuestro perfil de Github y crearemos un nuevo repositorio con el nombre y una  pequeña descripción de lo que se tratará este.

* Una vez echo eso, en nuestra consola pondremos el siguiente comando, seguido del nombre de usuario de nuestro perfil / nombre del repositorio.git

   ```git remote add origin git@github.com:PerlitaSolve/Rep_POO.git```

![image](https://github.com/user-attachments/assets/7e9c9457-7e03-42aa-8b78-a8217bc8618a)

* Después pondremos el comando 

   ```git remote```

Como resultado tendrá que arrojar "Origin"

![image](https://github.com/user-attachments/assets/50d7d35e-49a8-4ef9-8e56-37a2c416909d)

> Subir archivos
* Para poder subir los archivos de la carpeta donde nos ubicamos pondremos el comando 

```git push -u origin main```

![image](https://github.com/user-attachments/assets/e525a382-e182-4fd4-b122-f55db949cfca)

* Para comprobar pondremos el comando 

```git push```

![image](https://github.com/user-attachments/assets/e1a21ad9-0e14-48c5-87e1-576ac5b0ba60)

*Por último usaremos el comando 

```git pull```
Para jakar cualquier cambio de la lap, debe devolver que todo esta al día

![image](https://github.com/user-attachments/assets/db71549c-5abe-431a-a1f2-c76ded30b476)
