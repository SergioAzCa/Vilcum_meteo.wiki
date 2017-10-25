En primer lugar se declara la conectividad de los puertos analogicos que se declaran en OUTPUT
*   `pinMode(enable1, OUTPUT);`
*   `pinMode(enable2, OUTPUT);`

Posteriormente inicializamos el modulo DHT 👍 :
*   `dht.begin();`

Para unificar la velocidad de escritura en el NODE typing el siguiente código:
* `Serial.begin(115200);`
* `delay(10);`
Con el que pretendemos dar una velocidad de 115200 con un espaciado de tiempo de 1 milisegundo.

A continuación nos conectamos con la **RED WIFI**:
  
* `WiFi.begin(ssid, password);`
*   `Serial.print("Conectando con: ");`
*   `Serial.println(ssid);`
*   `WiFi.begin(ssid, password);`
*   `while (WiFi.status() != WL_CONNECTED) {`
*   `delay(500);`
*   `Serial.println("WiFi conectado satisfactoriamente");`
*   `server.begin();`
*   `Serial.print("Estado del servidor ");`
*   `Serial.print("http://");`
*   `Serial.print(WiFi.localIP());`
*   `Serial.println("/");`
*   `const int httpPort = 80;`

Con esta parte del código obtenemos una conexión con nuestra **red wifi** y marcamos la conectividad tanto con el servidor raspy como con la red.