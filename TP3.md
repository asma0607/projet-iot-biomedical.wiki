# TP3 – Communication I2C entre deux ESP32 + capteurs biomédicaux

**Date :** ../../2026

## 1. Bus I2C (figure imposée)
- **Maître :** ESP32 n°1 (connecté au WiFi, publie en MQTT)
- **Esclave :** ESP32 n°2, adresse I2C `0x55` (à vérifier dans le code : `I2C_DEV_ADDR`)
- **Câblage :** SDA IO21 ↔ IO21 · SCL IO22 ↔ IO22 · GND ↔ GND

**Cas d'utilisation dans notre projet :** l'esclave lit le capteur ……… et le maître lui demande la valeur toutes les … ms, puis l'envoie par MQTT à Node-RED.

**Codes d'erreur adaptés :** (ce que renvoie `Wire.endTransmission()` et ce qu'on fait dans chaque cas)
| Code | Signification | Notre réaction |
|---|---|---|
| 0 | succès | — |
| 2 | adresse non acquittée (esclave absent) | ……… |
| 3 | donnée non acquittée | ……… |
| 4/5 | autre erreur / timeout | ……… |

## 2. Capteurs biomédicaux testés
| Capteur | Grandeur | ESP32 | Test Serial Monitor | Remonté en MQTT → Node-RED |
|---|---|---|---|---|
| Heart Rate Monitor DFRobot | fréquence cardiaque | ……… | ✅/❌ | ✅/❌ |
| ……… | ……… | ……… | | |

## 3. Captures / photos
*(Photo à ajouter si besoin)*

## 4. Problèmes / solutions
- ……… → ………
