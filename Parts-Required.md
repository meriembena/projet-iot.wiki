# Composants nécessaires

Le système repose sur un ensemble de **composants électroniques** comprenant :

- la carte microcontrôleur
- les capteurs biométriques
- ainsi que les éléments de prototypage indispensables

Les références techniques sont indiquées afin de garantir la **reproductibilité du montage**, et chaque composant principal sera illustré par une **photo** pour faciliter son identification lors de l’assemblage.

---

## Composants principaux

### Arduino Uno R4 WiFi — Microcontrôleur
Base du système, assure :
- l’acquisition des données
- la communication via MQTT
- le traitement embarqué

---

### SparkFun AD8232 — Capteur ECG
Permet :
- la mesure du signal cardiaque
- l’analyse du rythme

> Les électrodes ECG sont fixées sur le corps et connectées au module AD8232.  
> Elles permettent de capter le signal cardiaque en temps réel.

---

### MAX30101 — Oxymètre
Utilisé pour mesurer :
- la fréquence cardiaque
- la saturation en oxygène (SpO₂)

---

### MPU6050 — Gyroscope & Accéléromètre
Permet :
- la détection de mouvements
- la détection de chutes
- l’analyse de l’orientation

---

### Grove GSR Sensor — Capteur de stress
Mesure :
- la conductance de la peau
- indicateur du stress physiologique

---

### Buzzer actif — Alerte sonore
Rôle :
- émission d’alertes en cas de situation critique
  (chute, stress élevé…)

---

## Accessoires & prototypage

Ces éléments permettent l’assemblage et les connexions du système :

- **Breadboard**
- **Câbles Dupont M-M et M-F**
- **Électrodes ECG** (posées sur le corps et reliées au module SparkFun)
