Primeras impresiones:

Un juego sencillo, interesante el derrapín ese que tiene el cuadradito que maneja el jugador. Hace que se sienta "real" y le da la sensación de tener peso. 

No es muy difícil así que con orgullo puedo decir que me lo pasé a la primera, como el trimestre. 

Cambiando los valores de var aceleración, var frenado, var gravedad y var velocidad_salto, las físicas cambian.
Grandes desafíos a la física mundana han sido planteados en esta actividad. Subiendo el frenado en mil unidades, el cuadrado se para ern seco, y cuanto más bajo mas distancia de frenado hay. 

Personalmente, me hace gracia poner una gravedad alta para que el cuadrado caiga en picado. 
También he cambiado el texto de "Pulsa R para repetir" por "Pulsa R para rodripetir". 


Los valores iniciales eran: 
@export var velocidad_maxima: float = 280.0
@export var aceleracion: float = 190.0
@export var frenado: float = 110.0
@export var gravedad: float = 950.0
@export var velocidad_salto: float = 365.0

Y lo he dejado así: 
@export var velocidad_maxima: float = 280.0
@export var aceleracion: float = 1190.0
@export var frenado: float = 10.0
@export var gravedad: float = 9550.0
@export var velocidad_salto: float = 1665.0


La verdad es que he probado más valores y como las variables son bastante auto-explicativas con su nombre, mas o menos se han cumplido mis expectativas (si subes el valor de gravedad, el personaje se desploma mas bruscamente, si bajas el frenado desliza más...etc). Me hizo gracia poner la gravedad a 0 porque el cuadrado se quedó flotando. Gracioso.

Voy a dejar todo como está porque me gusta así :D

He intentado crear la variable calor y tratar de correlacionarla con la variable aceleración para seguir el principio de "y cuanto más acelero, más calentito me pongo" pero la cosa acabó derivando en un debate cuántico sobre velocidad y aceleración. 
