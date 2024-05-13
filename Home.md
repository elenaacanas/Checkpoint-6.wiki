# ¿Para qué usamos Clases en Python?

Una clase en Python es una plantilla que se utiliza para crear objetos. Define el comportamiento y las propiedades que tendrán los objetos creados a partir de ella. Se utilizan principalmente por dos razones: modelar objetos del mundo real y organizar y estructurar el código de manera más efectiva. 

* Modelado de objetos del mundo real:
Las Clases permiten modelar objetos del mundo real y sus relaciones de manera precisa en el código. Por ejemplo, en el desarrollo de un sistema de gestión de una biblioteca podríamos tener clases como 'Libro' o 'Usuario' cada una con sus propiedades y métodos asociados que reflejen su comportamiento en el mundo real. Esto nos facilita la comprensión del código.

* Organización y estructuración del código:
Las clases proporcionan una forma de organizar y estructurar el código de manera más efectiva. Al agrupar datos y funcionalidades relacionadas en una clase, el código se vuelve más modular, lo que significa que está dividido en componentes más pequeños y autónomos. Esto nos facilita la comprensión del código, su reutilización y su mantenimiento a medida que el proyecto crece en tamaño y complejidad. 

En Python una clase se define utilizando la palabra clave 'class', seguida del nombre de la clase y dos puntos. Vemos un ejemplo de sus sintaxis con una clase llamada 'Animal':

	class Animal: 

Digamos que queremos representar animales en nuestro programa. Podríamos crear una clase llamada ‘Animal’ que tenga atributos como ‘nombre’, ‘edad’, y ‘tipo’. Aquí está cómo podríamos definir esa clase en Python:

	class Animal:
		def __init__(self, nombre, edad, tipo):
			self.nombre = nombre
			self.edad = edad
			self.tipo = tipo

		def hacer_sonido(self):
			pass

En este ejemplo, la palabra clave, ‘class’ se utiliza para definir una nueva clase llamada ‘Animal’. Dentro de la clase definimos un método especial llamado ‘__init__()’ que se llama el ‘constructor’. Este método se ejecuta automáticamente cada vez que creamos que una nueva instancia de la clase ‘ animal’. Toma argumentos como ‘nombre’, ‘edad’ y ‘tipo’ y los asigna a los atributos (‘self.nombre’, ‘self.edad’, ‘self.tipo’) de la instancia. 

Ahora vamos a crear una instancia de la clase ‘animal’:

	perro = animal(‘pipo’, 3, ‘perro’)

Aquí, creamos un nuevo objeto llamado ‘perro’ que es una instancia de la clase ‘animal’. Le pasamos los argumentos ‘Pipo’, ‘3’ y ‘perro’ al crear la instancia, que se asignan automáticamente a los atributos ‘nombre’, ‘edad’ y ‘tipo’ respectivamente.

Ahora que tenemos nuestro objeto ‘perro’, podemos acceder a sus atributos y métodos:

	print(perro.nombre)
	print(perro.edad)
	print(perro.tipo)

En resumen, las clases en Python son como moldes que te permiten crear objetos con atributos y comportamientos específicos. Son extremadamente útiles para organizar y estructurar tu código, especialmente cuando estás trabajando con múltiples objetos que comparten características comunes. 


# ¿Qué método se ejecuta automáticamente cuando se crea una instancia de una clase?

El método ‘__init__()’ en Python es un método especial que se ejecuta automáticamente cada vez que se crea una nueva instancia de una clase. Se utiliza para inicializar los atributos de la instancia recién creada. Piensa en él como el constructor de la clase que prepara la instancia para su uso. 

Sigamos con el ejemplo de la pregunta anterior en el que definimos la clase ‘Animal’:

	class animal:
		def __init__(self, nombre, edad, tipo):
			self.nombre = nombre
			self.edad = edad
			self.tipo = tipo

En esta clase ‘__init__()’ es el método constructor. Toma cuatro argumentos: ‘self’ (que se refiere a la instancia misma), ‘nombre’, ‘edad’ y ‘tipo’. Dentro del método, asignamos valores de estos argumentos a los atributos (‘self.nombre’, ‘self.edad’, ‘self.tipo’) de la instancia actual utilizado la sintaxis ‘self.atributo = valor’.

Ahora vamos a crear una instancia de la clase ‘animal’ y ver cómo se utiliza el método ‘__init__( )’:
		
		perro = animal(‘Pipo’, 3, ‘perro’)

Cuando creamos la instancia ‘perro’, Python automáticamente llama al método ‘__init__()’, pasando los valores ‘Fido’, ‘5’ y ‘perro’ como argumentos. Estos valores se asignan a los atributos ‘nombre’, ‘edad’, y ‘tipo’ de la instancia ‘perro’, respectivamente. 

	print(perro.nombre)

En este ejemplo pantalla imprimiría ‘Pipo’. Por tanto, el método ‘__init__()’ nos permite inicializar los atributos de una instancia cuando se crea. Es una parte fundamental de la programación orientada a objetos en Python y se utiliza ampliamente en la práctica para asegurar que los objetos se creen correctamente con los valores adecuados. 



# ¿Cuáles son los tres verbos de API?

Antes de conocer cuáles son los tres verbos de API es importante conocer qué es una API. Estas letras son las siglas de Interfaz de Programación de Aplicaciones y se trata de un conjunto de reglas y protocolos que permite que diferentes aplicaciones se comuniquen entre sí. Podríamos pensar en una API como un intermediario que permite que dos programas informáticos intercambien información y realicen acciones entre ellos de manera segura y eficiente. 

Una API proporciona una forma estandarizada y segura para que diferentes aplicaciones se comuniquen entre sí y accedan a los datos y funciones de otras aplicaciones o servicios. Es una herramienta fundamental en el desarrollo y es utilizada por desarrolladores en una amplia variedad de aplicaciones y servicios. 

Ahora sí, una vez que entendemos qué es una API, podemos conocer cuales son los tres verbos principales utilizados: GET, POST y DELETE.

* GET: Este verbo se utiliza para recuperar datos de un recurso. Cuando haces una solicitud GET a una API estás pidiendo que te devuelvan datos específicos del servidor. Por ejemplo, si estás construyendo una aplicación del tiempo, podrías usar una solicitud GET para obtener el pronóstico actual para una ubicación específica. 

* POST: El verbo POST se utiliza para enviar datos nuevos al servidor y crear un recurso. Cuando haces una solicitud POST a una API, estás enviado datos que la API puede procesar y almacenar en su base de datos. Por ejemplo, al enviar un formulario en un sitio web, los datos se envían al servidor utilizando una solicitud POST para que puedan ser procesados y almacenados.

* DELETE: Este verbo se utiliza para eliminar datos de un recurso en el servidor. Cuando haces una solicitud DELETE a una API, estás indicando al servidor que elimine el recurso especificado. Por ejemplo, en una aplicación de redes sociales, podrías usar una solicitud DELETE para eliminar una publicación que ya no deseas que aparezca en tu perfil. 

Estos tres verbos forman la base de la interacción con una API y se utilizan en una variedad de contextos para realizar diferentes operaciones en los datos y recursos del servidor. 

# ¿Es MongoDB una base de datos SQL o NoSQL?

Para poder responder a esta pregunta correctamente es necesario conocer cuales son las diferencias entre SQL y NoSQL. Aunque ambas sirven para almacenar y administrar datos, cada una tiene sus particularidades:

* SQL (Structured Query Language) es un lenguaje estandar utilizado para interactuar con bases de datos relacionales. Éstas se basan en un modelo de dtos tabular, donde los datos se organizan en filas y columnas dentro de tablas. Es ideal para aplicaciones que requieren transacciones complejas y relaciones entre los datos. 

* NoSQL (Not only SQL) se refiere a una amplia categoría de bases de datos que no siguen el modelo de datos tabular de las bases de datos racionales. Es decir, estas bases de datos NoSQL utilizan diferentes modelos de datos para almacenar información y cuentan con un esquema más flexible. Es ideal para aplicaciones que manejan grandes volúmenes de datos semi-estructurados.

La elección entre ambas dependerá por tanto de los requisitos de la aplicación y las características de los datos que se van a almacenar. 

MongoDB utiliza un enfoque de almacenamiento de datos basado en documentos, lo que significa que los datos se almacenan en documentos similares a JSON (JavaScript Object Notation), que son flexibles y pueden contener cualquier tipo de estructura de datos, como matrices, objetos anidados y campos de texto. Por tanto podríamos decir que estamos ante una base de datos NoSQL, ya que nos ofrece flexibilidad, escalabilidad y rendimiento para una amplia gama de aplicaciones y usos. Es muy útil para aplicaciones web y aplicaciones móvil que manejan grandes volúmenes de datos tanto semi-estrucutrados como no estructurados.

# ¿Qué es una API?

Una API (Interfaz de Programación de Aplicaciones) es un conjunto de reglas y protocolos que permite que diferentes aplicaciones se comuniquen entre sí. Piensa en una API como un intermediario que facilita la interacción entre dos programas informáticos, permitiendo que compartan datos y funcionalidades de manera segura y eficiente.

Para comprender mejor qué es una API, imagina una situación cotidiana: cuando usas una aplicación de entrega de alimentos para pedir comida, esa aplicación necesita comunicarse con el sistema de la empresa de entrega, verificar el menú, procesar el pago y luego coordinar con el restaurante y el repartidor para entregar tu pedido. Esta comunicación entre diferentes sistemas se realiza a través de una API.

En términos más técnicos, una API define los métodos y estructuras de datos que se pueden utilizar para acceder y manipular los servicios y datos ofrecidos por una aplicación o servicio web. Las APIs pueden ofrecer diferentes tipos de funcionalidades, como acceder a datos, enviar o recibir información, realizar operaciones específicas, entre otras.

Por ejemplo, vemos algunas APIs:

* API de Google Maps: Permite a los desarrolladores integrar funcionalidades de mapas y geolocalización en sus aplicaciones.

* API de PayPal: Permite a los desarrolladores integrar pagos electrónicos en sus aplicaciones.

En resumen, una API proporciona una interfaz estandarizada y estructurada para que diferentes aplicaciones se comuniquen entre sí y accedan a las funcionalidades y datos de otras aplicaciones o servicios. Es una herramienta fundamental en el desarrollo de software moderno y se utiliza en una amplia variedad de aplicaciones y servicios en línea.


# ¿Qué es Postman?

Postman es una herramienta utilizada por los desarrolladores para probar, desarrollar y documentar APIs. Proporciona una interfaz gráfica de usuario que permite enviar solicitudes HTTP a una API y recibir respuestas. Postman también permite organizar y guardar solicitudes para su uso posterior, así como automatizar pruebas y colaborar en equipo. Veamos algunas de sus características clave: 

Interfaz gráfica de usuario (GUI) intuitiva: Postman ofrece una interfaz de usuario intuitiva que facilita el envío y la recepción de solicitudes HTTP a través de una API. La interfaz de usuario permite a los usuarios crear, guardar y organizar solicitudes, así como ver las respuestas de manera clara y legible.

Envío de solicitudes HTTP: Postman permite a los desarrolladores enviar varios tipos de solicitudes HTTP, como GET, POST, PUT, DELETE, entre otros. Esto permite probar fácilmente diferentes rutas y métodos de una API.

Pruebas automatizadas: Postman permite a los desarrolladores escribir y ejecutar pruebas automatizadas para verificar el comportamiento de una API. Esto es útil para garantizar que una API funcione correctamente y cumpla con los requisitos de la aplicación.

Colecciones y entornos: Postman permite a los usuarios organizar solicitudes en colecciones y definir entornos para simplificar el proceso de prueba y desarrollo de API. Las colecciones permiten agrupar solicitudes relacionadas, mientras que los entornos permiten definir variables de entorno que se pueden usar en varias solicitudes.

Documentación de API: Postman permite a los desarrolladores crear documentación interactiva para sus API, lo que facilita que otros desarrolladores entiendan cómo utilizar la API y qué recursos están disponibles.

En resumen, Postman es una herramienta para trabajar con API, ya que proporciona una forma fácil y sencilla de probar, desrrollar y documentar API de manera eficiente y colaborativa. Es una herramienta muy utilizada por los desarrolladores de software por su flujo de trabajo. 


# ¿Qué es el polimorfismo?

El polimorfismo es un concepto fundamental en la programación orientada a objetos que permite que los objetos de diferentes clases puedan ser tratados de manera uniforme a través de una interfaz común. El término "polimorfismo" proviene del griego y significa "muchas formas", lo que refleja la capacidad de un objeto para asumir diferentes formas o comportamientos en función del contexto en el que se utiliza.

En términos más simples, el polimorfismo permite que un objeto pueda comportarse de diferentes maneras dependiendo de su tipo o clase. Esto significa que objetos diferentes pueden responder a la misma llamada de método de manera diferente, lo que permite escribir código más genérico y reutilizable.

Hay dos tipos principales de polimorfismo en la programación orientada a objetos:

* Polimorfismo de subtipos: En este tipo de polimorfismo, un objeto de una clase derivada puede ser tratado como un objeto de su clase base. Esto significa que un objeto de una clase hija puede reemplazar a un objeto de su clase padre en cualquier lugar donde se espere un objeto de la clase padre. Esto se basa en el principio de la herencia. Por ejemplo, si tienes una clase Animal y una clase Perro que hereda de Animal, puedes tratar a un objeto Perro como un Animal en cualquier lugar donde se espere un Animal.

* Polimorfismo de sobrecarga de métodos (o métodos polimórficos): En este tipo de polimorfismo, diferentes clases pueden tener métodos con el mismo nombre, pero con implementaciones diferentes. Cuando se llama al método con el mismo nombre en diferentes objetos, cada objeto ejecuta su propia implementación del método. Esto permite que los objetos de diferentes clases se comporten de manera diferente cuando se llama al mismo método. Por ejemplo, si tienes una clase Figura con un método calcular_area() y clases derivadas como Cuadrado y Círculo que sobrescriben este método, cada clase calculará el área de manera diferente según su forma.

El polimorfismo es un concepto poderoso que promueve la flexibilidad, la reutilización y la modularidad del código en la programación orientada a objetos. Permite escribir código más genérico y abstracto, lo que facilita la adaptación y la extensión del software en respuesta a los cambios en los requisitos.


# ¿Qué es un método dunder? 

Un método dunder, también conocido como método especial o método mágico, en Python, es un método con un nombre especial que contiene dobles guiones bajos (__) al principio y al final de su nombre. Estos métodos son llamados "dunder" como una abreviatura de "double underscore" (doble guion bajo).

Los métodos dunder son especiales porque Python los utiliza internamente para realizar ciertas operaciones específicas en objetos. Estos métodos permiten que los objetos se comporten de manera especial o personalizada en diferentes situaciones.

Algunos ejemplos comunes de métodos dunder incluyen:

* __init__(): Este es el método constructor de una clase en Python. Se llama automáticamente cuando se crea una nueva instancia de la clase y se utiliza para inicializar los atributos del objeto.

* __str__() y __repr__(): Estos métodos se utilizan para representar un objeto como una cadena de texto. __str__() se llama cuando se utiliza la función str() para convertir un objeto a una cadena, mientras que __repr__() se llama cuando se utiliza la función repr() para obtener una representación "formal" del objeto.

* __add__(), __sub__(), __mul__(), etc.: Estos métodos se utilizan para definir el comportamiento de los operadores aritméticos +, -, *, etc. cuando se aplican a objetos de una clase personalizada.

* __len__(): Este método se utiliza para devolver la longitud de un objeto, como una lista o una cadena, cuando se llama la función len().

Los métodos dunder permiten que los objetos en Python se comporten de manera similar a los tipos de datos incorporados en el lenguaje, como cadenas, listas y números. Esto hace que el código sea más intuitivo y legible, ya que los objetos personalizados pueden utilizar las mismas convenciones y operaciones que los tipos de datos estándar de Python.



# ¿Qué es un decorador de python?

En Python, un decorador es una función que toma otra función como argumento y devuelve una función modificada o extendida. Los decoradores se utilizan para agregar funcionalidades adicionales a una función sin modificar su código interno. Esto permite modificar el comportamiento de una función de manera modular y reutilizable.

Para entender mejor cómo funcionan los decoradores, aquí hay un ejemplo simple:

Supongamos que tenemos una función llamada saludar() que simplemente imprime un saludo:

	def saludar():
		print(‘¡Hola!’)

Ahora supongamos que queremos agregar alguna funcionalidad adicional a esta función como imprimir la hora actual cada vez que llamemos a la función ‘saludar()’. Podemos hacerlo utilizando un decorador.

Veamos un ejemplo en el que se incluye un decorador simple que agrega la funcionalidad de imprimir la hora actual antes de llamar a la función original:

	import datetime
	
	def imprimir_hora(func):
		def wrapper():
			print(datetime.datetime.now())
			func()
		return wrapper

	@imprimir_hora
	def saludar():
		print(‘¡Hola!’)

	saludar()

En este ejemplo, imprimir_hora() es un decorador que toma la función func como argumento. En el interior del decorador, definimos una función llamada wrapper() que imprime la hora actual y luego llama a la función func. Finalmente, el decorador devuelve la función wrapper() modificada.

El símbolo @ se utiliza para aplicar el decorador a la función saludar(). Esto es equivalente a llamar saludar = imprimir_hora(saludar).

Cuando llamamos a saludar(), en realidad estamos llamando a la función wrapper() que fue devuelta por el decorador imprimir_hora(). Esto significa que primero se imprime la hora actual y luego se llama a la función saludar() original.

Los decoradores son una característica poderosa de Python que se utilizan ampliamente en bibliotecas y marcos de desarrollo para agregar funcionalidades adicionales a funciones y métodos de manera limpia y elegante. Permiten modularizar el código y mejorar la legibilidad y mantenibilidad del mismo.
