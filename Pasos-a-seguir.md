# Preparación del NODEMCU
### Librerias externas 
En primer lugar marcaremos las pautas para el funiconamiento de la estación meteorológica añadiendo las librerias que utilizaremos para ello añadiremos:
`#include <DHT.h> // DHT SENSOR
#include <ArduinoJson.h> // JSON
#include <ESP8266WiFi.h> //WIGI
#include <ESP8266HTTPClient.h> //CONEXIÓN GET POST`

### Preparación de las variables para la inicialización de los valores que se utilizaran después en la generación del código:
`int V;
int ilum;
int valor;
//FIN CONSTANTES
///PINES
#define DHTTYPE DHT22
#define DHTPIN 2 // 
DHT dht(DHTPIN, DHTTYPE);
int sensorPin = A0;    // Llamada para LDR y los demas sensores que necesiten entrada analogica
int enable1 = 15;      // Entrada del LDR
int enable2 = 13;      // ENTRADA sensor lluvia`

para la conexión con nuestra red WIFI para ello utilizaremos lo siguiente : 
