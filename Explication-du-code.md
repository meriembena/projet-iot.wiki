## 1. Configuration WiFi et MQTT
### Code correspondant :
```cpp
const char* ssid = "Redmi";
const char* password = "Mmmm123@";
const char* mqtt_server = "broker.hivemq.com";
const int mqtt_port = 1883;

WiFiClient wifiClient;
PubSubClient client(wifiClient);
```
Définit le SSID et mot de passe WiFi.


Définit le serveur MQTT et le port.


Initialise les clients WiFi et MQTT pour la communication.


## 2. Callback MQTT – Contrôle du buzzer
### Code correspondant :
```cpp
void callback(char* topic, byte* payload, unsigned int length) {
  ...
  if (String(topic) == topic_buzzer) {
    if (msg == "ON") tone(BUZZER_PIN, BUZZER_FREQ);
    else if (msg == "OFF") noTone(BUZZER_PIN);
  }
}
```
Permet de recevoir les messages MQTT depuis Node-RED.


Active ou désactive le buzzer selon la commande "ON" ou "OFF".


## 3. Initialisation WiFi
### Code correspondant :
```cpp
void setup_wifi() {
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED && attempts < 20) { delay(500); ... }
}
```
Tente de se connecter au réseau WiFi.


Vérifie la connexion et affiche l’adresse IP.


## 4. Initialisation des capteurs
### Code correspondant :
```cpp
// MPU6050
Wire.beginTransmission(MPU_addr);
Wire.write(0x6B); Wire.write(0);
Wire.endTransmission(true);
```
```cpp
// MAX30101
particleSensor.begin(Wire, I2C_SPEED_STANDARD);
particleSensor.setup(0xFF, 4, 2, 100, 411, 4096);
particleSensor.setPulseAmplitudeRed(0xFF);
```
```cpp
// GSR
int testGSR = analogRead(GSR_PIN);
```
MPU6050 : active le capteur et vérifie la connexion I2C.


MAX30101 / Oxymètre : initialise les LEDs et le mode Red+IR.


GSR : teste la lecture analogique du capteur de stress.


## 5. Lecture et traitement du MPU6050
### Code correspondant :
```cpp
Wire.requestFrom(MPU_addr, 14, true);
AcX = Wire.read() << 8 | Wire.read();
pitch = atan2(AcY, sqrt((long)AcX * AcX + (long)AcZ * AcZ)) * 180.0 / PI;
roll = atan2(-AcX, AcZ) * 180.0 / PI;
if (abs(pitch) > 70 || abs(roll) > 70) fallDetected = true;
```
Lit les valeurs accélération et gyroscope via I2C.


Calcule pitch et roll pour déterminer la position et détecter une chute.


## 6. Lecture et traitement du GSR
### Code correspondant :
```cpp
long gsrSum = 0;
for(int i = 0; i < 10; i++) { gsrValue = analogRead(GSR_PIN); gsrSum += gsrValue; delay(5); }
gsrAverage = gsrSum / 10;
```
Moyenne de 10 mesures pour réduire le bruit.


Détermine le niveau de stress (CALME, NORMAL, STRESS_ELEVE).


## 7. Lecture et traitement de l’oxymètre (MAX30101)
### Code correspondant :
```cpp
irValue = particleSensor.getIR();
redValue = particleSensor.getRed();
if (fingerDetected && checkForBeat(irValue)) { ... }
```
Lit les valeurs IR et rouge.


Détecte la présence du doigt et calcule les battements par minute (BPM).


## 8. Lecture ECG et électrodes
### Code correspondant :
```cpp
if ((digitalRead(LO_PLUS) == 1) || (digitalRead(LO_MINUS) == 1)) electrodesConnected = false;
else ecgValue = analogRead(ECG_OUTPUT);
```
Vérifie que les électrodes sont connectées.


Lit la valeur ECG analogique.


## 9. Publication des données MQTT
### Code correspondant :
```cpp
StaticJsonDocument<600> doc;
doc["timestamp"] = millis();
doc["deviceId"] = "uno-r4-health-001";
...
client.publish(topic_health, jsonBuffer);
```
Regroupe toutes les mesures et alertes dans un JSON.


Publie les données sur le topic MQTT pour le dashboard Node-RED.


## 10. Boucle principale (loop)
Vérifie WiFi et MQTT.


Lit tous les capteurs.


Publie les données toutes les 2 secondes.


Affiche les informations et alertes dans le Serial Monitor pour le suivi.

