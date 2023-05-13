## CLASES Y METODOS EN PYTHON

Python es un lenguaje orientado a objetos por lo que tiene soporte de primer nivel para la creación de clases, una clase
es un elemento de la programación orientada a objetos que actúa como una plantilla y va a definir las características y 
comportamientos de una entidad.

Para la creación de una clase se utilizara la palabra class seguido del nombre que le queramos poner a esa clase y al final de esta dos puntos.
Esta creara la indentacion para poder escribir los métodos dentro de esta. Se sabe que las clases pueden contener funciones, a las que llamamos métodos. Para ello se va a usar la nomenclatura **_def nombremetodo(self)_**, donde este también estará indentado para saber que esta dentro de la clase; todos los metodos definidos dentro de una clase deberan estar definidos y por convencion se le llama **_self_** no es mas que el objeto.

Una clase también puede contener variables, a las que se conoce con el nombre de atributos. Para crear atributos definimos un método especial llamado __init__(), que es invocado por Python automáticamente siempre que se crea una instancia de la clase (conocido también como constructor o inicializador).
Los atributos son como propiedades que queremos añadir a la clase (tipo). Por ejemplo, a una clase **_Coche_**, vamos a añadir dos atributos: **_nombre_** y **_ruedas_**.

Se a mencionado anteriormente que los métodos son como funciones. Sin embargo, la principal diferencia es que los métodos necesitan tener un argumento convenientemente llamado **_self_**, que se refiere al objeto del método que está siendo llamado (es decir coche). En una llamada al método, no necesitamos pasar **_self_** como un argumento, Python se encargará de eso por nosotros.

![](https://j2logo.com/wp-content/uploads/esquema-de-una-clase-en-Python-1024x474.png)

El esquema anterior define la clase Coche. Dicha clase establece una serie datos, como ruedas, color, aceleración o velocidad y las operaciones acelera() y frena().

## OBJETOS EN PYTHON
Cuando se crea una variable de tipo Coche, realmente se está instanciando un objeto de dicha clase. En el siguiente ejemplo se crean dos objetos de tipo Coche:

**_c1 = Coche('rojo', 20)_**

**_print(c1.color)_**

**_rojo_**

**_print(c1.ruedas)_**

**_4_**

**_c2 = Coche('azul', 30)_**

**_print(c2.color)_**

**_azul_**

**_print(c2.ruedas)_**

**_4_**