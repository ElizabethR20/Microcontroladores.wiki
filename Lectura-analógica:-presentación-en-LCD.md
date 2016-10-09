##### UNIVERSIDAD LATINA DE COSTA RICA - BACHILLERATO EN INGENIERÍA ELECTRÓNICA - MICROCONTROLADORES
##### Urias Cascante / Elizabeth Rodríguez

##### Lectura analógica y presentación en LCD
###### Descripción del Sistema
El sistema consiste en la implementación de un circuito capaz de medir la intensidad luminosa y presentar dicho resultado en la pantalla LCD, mientras que a su vez se ejecuta el parpadeo de un led en segundo plano. Para la implementación del sistema antes mencionado se hizo uso de dos tipos de programación: una de forma secuencial haciendo uso de delays y otra por medio de máquinas de estado.

###### Listado de componentes
1. Arduino Uno
2. LCD Keypad Shield 1602
3. Fotorresistor
4. Resistencia de 3.3Kohms (1) / 330ohms (1)
5. Led rojo

###### Diagrama del circuito

###### Código sin máquinas de estados
```
#include <LiquidCrystal.h> //libreria de la LCD.
LiquidCrystal lcd(8, 9, 4, 5, 6, 7); //pines en los que la conecté

const int lectura = A1; //aquí inicio al pin A1 como pin de la lectura analógica.
const int led = A5; //aquí inicio al pin A5 como pin del led.

void setup() {
  //Iniciando la LCD
 lcd.begin(16, 2); //indicando el número de columnas y de filas
 
 //Para fijar un texto constante.
 lcd.setCursor (0,0); //indico en que columna y en que fila iniciar a escribir el texto de abajo
 lcd.print("Intensidad luz:"); //texto invariante

 //Poniendo como salida digital al pin del led.
 pinMode(led,OUTPUT); //aqui hago que el pin A5 sea una salida digital.
 
}

void loop() {
  //INICIA LECTURA DEL SENSOR DE LUZ.
  int valor = analogRead(lectura);
  int luz = map(valor, 0, 1023, 0, 100);

  //INICIA IMPRESION DE LOS VALORES.
  lcd.setCursor(0,1);
  lcd.print(luz);
  lcd.setCursor(3,1);
  lcd.print("%"); 
  
  
  //INICIA PARPADEO DEL LED.
  digitalWrite(led,HIGH);
  delay(1000);
  digitalWrite(led,LOW);
  delay(1000);
}
```

###### Código con máquinas de estados
```
#include <LiquidCrystal.h>
LiquidCrystal lcd(8, 9, 4, 5, 6, 7);//pines en los que esta conectada la pantalla

const int lectura = A1;
const int led = A5;

void setup() {
  lcd.begin(16, 2); //se indica que es una LCD de 16 columnas y 2 filas 
  lcd.setCursor(0, 0); //Posición en la que se va a empezar a escribir
  lcd.print("Intensidad luz:");
  Serial.begin(9600);
  pinMode(led, OUTPUT);
}

void loop() {
  maquinaEstadosSensor();
  maquinaEstadosLED();
}


//Máqina de estados del led.
int estadoled = LOW;
unsigned long tiempoAnterior = 0;
const long espera = 1000;

void maquinaEstadosLED() {
  unsigned long tiempoTranscurrido = millis();
  switch (estadoled) {
    case LOW:
      if (tiempoTranscurrido - tiempoAnterior >= espera) {
        tiempoAnterior = tiempoTranscurrido;
        estadoled = HIGH;
        digitalWrite (led, estadoled);
      }
      break;
    case HIGH:
      if (tiempoTranscurrido - tiempoAnterior >= espera) {
        tiempoAnterior = tiempoTranscurrido;
        estadoled = LOW;
        digitalWrite (led, estadoled);
      }
      break;
  }
}

//Máquina de estados Sensor
int estadoActual = 1; //valores 1 y 2.
int valorAnterior = 0;
int luz = 0;

void maquinaEstadosSensor() {
  int valorActual = 0;
  switch (estadoActual) {
    case 1:
      valorActual = analogRead(lectura);
      if (valorActual != valorAnterior) {
        luz = map(valorActual, 0, 1023, 0, 100);
        valorAnterior = valorActual;
        estadoActual = 2;
      }
      break;
    case 2:
      lcd.setCursor(0, 1);// Ubicar cursor columna 0, fila 1 
      lcd.print(luz);
      lcd.setCursor(3, 1);// Ubicar cursor en columna 3, fila 1
      lcd.print("%");
      estadoActual = 1;
      break;
  }

}
```
###### Descripción de código con máquinas de estados
Para la elaboración de este proyecto fue necesario incluir la librería _LiquidCrystal.h_ que permite utilizar correctamente la pantalla LCD, a su vez, se declararon constantes que albergan datos que deben ser leídos o escritos para realizar un proceso determinado. Para asegurar el correcto funcionamiento sin pérdidas de información se optó por implementar máquinas de estados, por lo que ambas rutinas se ejecutan simultáneamente sin afectarse mutuamente.

El sistema va a contar con dos máquina de estados: una para controlar el parpadeo del led y otra para realizar la lectura y escritura del valor analógico en el LCD. Para la máquina de estados que controla el parpadeo del led se definió una variable encargada de contar el tiempo transcurrido entre cada cambio de estado del led, además se crearon dos estados que definen el comportamiento dadas las diversas condiciones, es decir, estado de encendido y apagado. Cuando el led se encuentra en estado de apagado se verifica si ha transcurrido el tiempo establecido de espera, mientras ese tiempo no se cumpla, el led va a permanecer apagado y el próximo estado a ejecutarse será el estado de encendido. Luego, cuando el led se encuentra en el estado de encendido se vuelve a verificar si ha transcurrido el tiempo establecido de espera,  mientras ese tiempo no se cumpla, el led va a permanecer encendido y el próximo estado a ejecutarse será el estado de apagado.

Para la máquina de estados que controla la lectura de la variable analógica y su debida escritura en el LCD, se definieron las variables pertinentes para la simplificación de la sintaxis del código _(estadoActual,valorAnterior,valorActual y luz)._ Además se crearon dos estados, en el estado 1 se realiza la lectura del valor analógico para luego ser asignado a la variable _valorActual_ y seguidamente se procede a comparar esta variable con el valor almacenado en _valorAnterior_, cuando estos valores son diferentes se realiza una conversión del valor analógico a un valor porcentual de 0 a 100 mediante el comando _map()_ el cual es almacenado en _luz_, luego el dato almacenado en _valorActual_ es asignado a _valorAnterior_ y seguidamente se pasa al estado 2. Cabe destacar que mientras _valorActual_ sea igual que _valorAnterior_, es decir, que no se registre ningún cambio, no se realizará ninguna operación. En el estado 2 se realiza el proceso para imprimir el resultado almacenado en_luz_ y seguidamente se pasa al estado 1. 

###### Resultados obtenidos
Al poner a funcionar ambas programaciones en el Arduino se notó una difencia importante. En la programación que no contiene máquinas de estados se observa un retardo en la respuesta del sensor de luz causando pérdidas de información, esto se debe a que el _delay_ utilizado en los parpadeos del led genera pausas totales en la ejecución de instrucciones del microcontrolador, provocando que durante el tiempo de ese _delay_ el microprocesador no capte las variaciones que se producen en la entrada correspondiente a la lectura del dato analógica. 
En la programación por máquinas de estado, estos _delays_ son sustituidos por la función _millis_, la cual nos permite medir el tiempo transcurrido y así poder realizar comparaciones del mismo, tomando las de decisiones acorde al resultado obtenido, lo cual mejora en gran manera el rendimiento del microprocesador. Por esta razón es necesaria la implementación de máquinas de estado para así tener una ejecución paralela en lugar de una secuencial. 

