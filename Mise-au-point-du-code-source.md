# Mise au point du code

## 1. Configuration WiFi et MQTT

### Code correspondant
~~~cpp
const char* ssid = "Redmi";
const char* password = "Mmmm123@";
const char* mqtt_server = "broker.hivemq.com";
const int mqtt_port = 1883;

WiFiClient wifiClient;
PubSubClient client(wifiClient);
~~~

### Description
- Définit le **SSID** et le **mot de passe WiFi**.
- Définit le **serveur MQTT** et le **port de communication**.
- Initialise les clients **WiFi** et **MQTT**.

---

## 2. Callback MQTT – Contrôle du buzzer

### Code correspondant
~~~cpp
void callback(char* topic, byte* payload, unsigned int length) {
  ...
  if (String(topic) == topic_buzzer) {
    if (msg == "ON") tone(BUZZER_PIN, BUZZER_FREQ);
    else if (msg == "OFF") noTone(BUZZER_PIN);
  }
}
~~~

### Description
- Réception des **messages MQTT** depuis Node-RED.
- Contrôle du **buzzer** selon la commande reçue :
  - **ON** : activation
  - **OFF** : arrêt

---

## 3. Initialisation WiFi

### Code correspondant
~~~cpp
void setup_wifi() {
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED && attempts < 20) {
    delay(500);
    ...
  }
}
~~~

### Description
- Connexion au réseau **WiFi**.
- Vérification de l’état de connexion.
- Affichage de l’**adresse IP**.

---

## 4. Initialisation des capteurs

### Code correspondant
~~~cpp
// MPU6050
Wire.beginTransmission(MPU_addr);
Wire.write(0x6B);
Wire.write(0);
Wire.endTransmission(true);

// MAX30101
particleSensor.begin(Wire, I2C_SPEED_STANDARD);
particleSensor.setup(0xFF, 4, 2, 100, 411, 4096);
particleSensor.setPulseAmplitudeRed(0xFF);

// GSR
int testGSR = analogRead(GSR_PIN);
~~~

### Description
- **MPU6050** : activation et test I2C.
- **MAX30101** : initialisation LEDs et mode **Red + IR**.
- **GSR** : test de lecture analogique.

---

## 5. Lecture et traitement du MPU6050

### Code correspondant
~~~cpp
Wire.requestFrom(MPU_addr, 14, true);
AcX = Wire.read() << 8 | Wire.read();
...
pitch = atan2(AcY, sqrt((long)AcX * AcX + (long)AcZ * AcZ)) * 180.0 / PI;
roll = atan2(-AcX, AcZ) * 180.0 / PI;

if (abs(pitch) > 70 || abs(roll) > 70)
  fallDetected = true;
~~~

### Description
- Lecture accélération et gyroscope.
- Calcul des angles **pitch** et **roll**.
- Détection d’une **chute**.

---

## 6. Lecture et traitement du GSR

### Code correspondant
~~~cpp
long gsrSum = 0;
for (int i = 0; i < 10; i++) {
  gsrValue = analogRead(GSR_PIN);
  gsrSum += gsrValue;
  delay(5);
}
gsrAverage = gsrSum / 10;
~~~

### Description
- Moyenne de **10 mesures**.
- Détermination du niveau de stress :
  - **CALME**
  - **NORMAL**
  - **STRESS ÉLEVÉ**

---

## 7. Lecture et traitement de l’oxymètre (MAX30101)

### Code correspondant
~~~cpp
irValue = particleSensor.getIR();
redValue = particleSensor.getRed();

if (fingerDetected && checkForBeat(irValue)) {
  ...
}
~~~

### Description
- Lecture IR et Rouge.
- Détection du doigt.
- Calcul du **BPM**.

---

## 8. Lecture ECG et électrodes

### Code correspondant
~~~cpp
if ((digitalRead(LO_PLUS) == 1) || (digitalRead(LO_MINUS) == 1))
  electrodesConnected = false;
else
  ecgValue = analogRead(ECG_OUTPUT);
~~~

### Description
- Vérification de la connexion des **électrodes**.
- Lecture du signal **ECG**.

---

## 9. Publication des données MQTT

### Code correspondant
~~~cpp
StaticJsonDocument<600> doc;
doc["timestamp"] = millis();
doc["deviceId"] = "uno-r4-health-001";
...
client.publish(topic_health, jsonBuffer);
~~~

### Description
- Création d’un **JSON** regroupant toutes les mesures.
- Publication sur le **broker MQTT** pour Node-RED.

---

## 10. Boucle principale (loop)

### Fonctionnement
- Vérifie les connexions **WiFi** et **MQTT**.
- Lit tous les **capteurs**.
- Publie les données toutes les **2 secondes**.
- Affiche les informations dans le **Serial Monitor**.
