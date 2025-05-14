#Reporte Primer Programa, Programa en Java

Primer Programa=> "Hola Mundo"

>Creación de carpeta

Para iniciar necesitaremos situarnos en una carpeta especifica para la materia donde guardaremos los archivos realizados.

* Para ello pondremos el comando "cd" y agregaremos el nombre de la carpeta a donde queremos movernos.

    ```cd POO```

* En caso de no tener una carpeta se podrá crear con el comando "mkdir" seguido del nombre de la carpeta. 

    ```mkdir POO```

>Creación Programa 01

* Para crear el archivo pondremos el comando "vim" seguido del nombre del archivo y con la extensión según el documento a realizar

    ```vim HelloWorld.java```

* Para modificar se pone ```i``` y dejará de escribir y para poder salir de ahí pondremos un ```esc```

* Los archivos se deben de llamar igual que la clase

Dentro desde nuestro Programa escribiremos:

```
  public class HelloWorld{
     public static void main(String[] args){
        System.out.println("Hello World");
     }
  }
```
* Cuando se acabe de escribir y ya se haya puesto el ```esc```, se pondrá ```:q``` o ```:q!``` para cerrar el archivo sin guardar algún cambio

* Para guardar los cambios en el documento se pondrá, despues del ```esc```, el comando ```:wq```

* En caso de querer visualizar el contenido del archivo se colocará el comando "cat" seguido del nombre del archivo y su extensión.

     ```cat HelloWorld.java```

>Ejecución del Programa 01

Para poderlo ejecutar pondremos tres comandos seguidos:
1.  Pondremos "java nombre.extensión"

     ```java HelloWorld.java```

2. El segundo será "javac nombre.extensión"

     ```javac HelloWorld.java```

3. Como último "java nombre"

     ```java HelloWorld```

> Evidencia de la Ejecución del Programa
  
  
![ege](https://github.com/user-attachments/assets/61f8e921-c474-46b9-87c6-7064b01502c0)


  
