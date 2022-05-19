## Diego García Rueda A01735217
# Introducción
En esta reporte se muestra el proceso de realización de la Actividad 4, esta consiste en desarrollar una aplicación que permita interactuar con objetos gráficos, en la que se pide al usuario que se ingrese la siguiente información:
* Nombre del archivo que se va a crear con la App.
* Texto que se escribirá en el archivo creado
* Numero de veces que se repetirá el texto ingresado anteriormente.

Las acciones que realizara la App a partir de la información ingresada son:
* Crear el documento .txt con el nombre ingresado.
* Escribir en el documento creado el texto ingresado por el usuario.
* Analizar el documento determinando el numero de consonantes y vocales que tiene el texto.

Para realizar las acciones anteriores el usuario tendrá que hacer click en el botón "Analizar" posterior a haber ingresado la información solicitada. en este reporte se detallara el proceso realizado para poder llevar a cabo esta actividad.

# Desarrollo
## Interfaz en QT Designer 
Para realizar la interfaz de la App se hizo del programa _QT Designer_. En este programa se seleccionaron los componentes gráficos que se requieren para la aplicación, y se modificaron algunas características como la fuente y el tamaño de la letra utilizados en las _labels_ y en  los componentes gráficos.

Para esta aplicación se usaron labels, lineEdits (funcionan como **Input** de la información del usuario), un botón y textbrowsers(funcionan como **Outputs**, en ellos se imprimen el numero de vocales y consonantes del programa). El diseño de la App quedo de la siguiente manera:
![image](https://user-images.githubusercontent.com/100871742/169304767-2f4af3d2-463a-42cc-baed-97d0c8a93e4b.png)

El diseño anterior se guardo como un archivo con al extensión **.ui** para convertirlo a un archivo **.py* se realizo el siguiente comando en la Command Window:
**pyuic5.exe -x Interfaz1.ui -o Interfaz.py** lo que genero el documento **Interfaz.py** sera con este que se realizara el programa que configurara las acciones de la interfaz creada.

## Código Python - Programación de la Interfaz
Para la programación de la Interfaz gráfica se utilizo el archivo **Act4Mod4.py**, a continuación se explicara el funcionamiento del código detallando cada una de sus partes. 

Lo primero que se realizo fue importar las librerias necesarias, elementos de _PyQt5_ y el archivo *Interfaz.py* creado anteriormente, sera de este archivo que se extraerán los elementos gráficos como objetos.

```py
import sys
import os
from PyQt5 import QtGui, QtCore
from Interfaz import*
```
En la interfaz grafica el elemento que es el que realiza todas las acciones de la App es el boton, debido a lo anterior se crea una función llamada _actualizar_, esta función será la que creara el archivo .txt y analizará la información ingresada por el usuario. La información ingresada por el usuariao en los LineEdit, se guarda en las variables: _name_archivo_, _data_archivo_ y number_lines_ estas variables seran utilizadas como parametros para las funciones _create_ y _analize_.
```py
 self.pushButton.clicked.connect(self.actualizar)


    def actualizar(self):
        name_archivo = self.lineEdit.text()
        data_archivo = self.lineEdit_2.text()
        number_lines = int(self.lineEdit_3.text())

        self.create(name_archivo, data_archivo, number_lines)
        #self.lineEdit.setText("Acabas de hacer clic en el boton!")
        # escribir       name_archivo = self.lineEdit.setText("")
        self.analize(data_archivo, number_lines)
```

La función _Create_ consiste primero en determinar la Dirección en la que se quiere crear el archivo usando el nombre del archivo ingresado por el usuario, este archivo se abre en formato de escritura y mediante un ciclo for usando como limite el número de lineas se escribe el texto iterando por el número de lineas, finalmente se cierra el archivo.
 
```py
def create(self, name, data, lines):
        address = "/Users/godie/Documents/PYTHON/FJ2020/" + name + ".txt"
        f = open (address, 'w')
        for i in range (0, lines):
            f.write(data + "\n")
        f.close()
```
La función _Analize_ determina mediante un vector de vocales la cantidad de vocales y consonantes que hay en el texto mediante el uso de 2 contadores: _vowels_count_ y _consonant_count_, para las comparaciones se realiza un ciclo for que revisa cada caracter de la linea de texto, en caso de que el carácter analizado sea una vocal _vowels_count_ se incrementará.
En caso contrario que no sea una vocal se revisa que el carácter no sea un espacio o un salto de linea mediante un _if_, en caso de que pase estas revisiones entonces _consonant_count_ se incrementará.

Cada incremento es equivalente al numero de lineas, esto es así para considerar todas las lineas del archivo. Finalmente usando los _textBrowser_ de la interfaz gráfica se muestran los valores de ambos contadores mediante _setText_.

```py
    def analize(self, data, lines):
        x = ['a', 'e', 'i', 'o', 'u']
        vowels_count = 0
        consonant_count = 0
        for letra in data:
            if letra.lower() in x:
                vowels_count += lines
            else:
                if letra.lower() != " " and letra.lower != "\n":
                     consonant_count += lines               
        self.textBrowser.setText(str(vowels_count))
        self.textBrowser_2.setText(str(consonant_count))
````

## Ejemplo y Resultados obtenidos
En el siguiente ejemplo se muestra un ejemplo en el que al usar la App se realizara el archivo con las características indicadas y de igual manera se analiza la cantidad de vocales y de consonantes en el texto. El ejemplo se muestra en las siguientes imágenes:
![image](https://user-images.githubusercontent.com/100871742/169339727-a0844e57-e25d-4536-b499-1202948cb882.png)
![image](https://user-images.githubusercontent.com/100871742/169340164-3d495025-5e0d-43e6-9c41-9b1f76a23343.png)

Se puede observar que los resultados obtenidos son correctos, primero la creacion del archivo con el nombre e información ingresados por el usuario es correcta, de igual manera el análisis del texto es correcta ya que en total en el documento hay 80 vocales y 70 consonantes, resultado que se imprime en los _textBrowser_ lo que indica que la App funciona correctamente cumpliendo con todos los objetivos establecidos.

#Conclusión
Mediante el desarrollo de esta aplicación se pudo apreciar la importancia y potencial que tienen este tipo de aplicaciones usando algunos programas externos como herramientas como es el caso de _QT Designer_, a pesar de que esn esta activdad se utilizaron pocos elementos gráficos en el programa se puede observar la gran cantidad de componentes lo que deriva en una cantidad de usos o aplicaciones bastante grandes. Finalmente quisiera destacar la facilidad que existió al programar la interfaz usando _Python_ concluyendo que el desarrollo de estas actividades es bastante sencillo y efectivo.