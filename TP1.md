# TP1 – Familiarisation avec l'ESP32, Linux sur RaspPi, démarrage du projet

**Date :** ../../2026 · **Répartition :** ……… (ESP32) · ……… (Raspberry Pi)

## 1. Schéma de notre architecture
```mermaid
flowchart LR
  subgraph WIFI["Réseau WiFi de l'école (adresses IP attribuées par DHCP)"]
    PC["PC de salle TP<br/>ssh iot@IP_RaspPi<br/>Node-RED : http://IP_RaspPi:1880"]
    RPI["Raspberry Pi 4<br/>Mosquitto = broker MQTT (port 1883)<br/>Node-RED (port 1880)<br/>IP : xxx.xxx.xxx.xxx<br/>MAC WiFi : XX:XX:XX:XX:XX:XX"]
    ESP1["ESP32 n°1 – MAÎTRE I2C<br/>client MQTT<br/>IP : xxx.xxx.xxx.xxx<br/>MAC : XX:XX:XX:XX:XX:XX"]
    ESP3["ESP32 n°3<br/>client MQTT<br/>IP : xxx.xxx.xxx.xxx<br/>MAC : XX:XX:XX:XX:XX:XX"]
  end
  ESP2["ESP32 n°2 – ESCLAVE I2C<br/>adresse I2C : 0x55<br/>pas de WiFi<br/>MAC : XX:XX:XX:XX:XX:XX"]

  PC <-->|"SSH / HTTP"| RPI
  RPI <-->|"MQTT"| ESP1
  RPI <-->|"MQTT"| ESP3
  ESP1 ===|"bus I2C filaire<br/>SDA IO21 - IO21<br/>SCL IO22 - IO22<br/>GND - GND"| ESP2

  classDef pc fill:#00ACC1,color:#fff,stroke:#00838F
  classDef rpi fill:#D81B60,color:#fff,stroke:#AD1457
  classDef master fill:#FB8C00,color:#fff,stroke:#E65100
  classDef slave fill:#43A047,color:#fff,stroke:#2E7D32
  classDef esp fill:#8E24AA,color:#fff,stroke:#6A1B9A
  class PC pc
  class RPI rpi
  class ESP1 master
  class ESP2 slave
  class ESP3 esp
  style WIFI fill:#E3F2FD,stroke:#1E88E5,stroke-width:3px
  linkStyle 3 stroke:#43A047,stroke-width:4px
```

## 2. Adresses relevées (indispensables pour la suite)

| Équipement | Rôle | Adresse MAC | Adresse IP | Étiquette sur la breadboard |
|---|---|---|---|---|
| Raspberry Pi 4 | Broker MQTT + Node-RED | XX:XX:XX:XX:XX:XX | xxx.xxx.xxx.xxx | — |
| ESP32 n°1 | Client MQTT + **maître I2C** | XX:XX:XX:XX:XX:XX | xxx.xxx.xxx.xxx | « ESP1 » |
| ESP32 n°2 | **Esclave I2C** (adresse `0x55`) | XX:XX:XX:XX:XX:XX | pas de WiFi | « ESP2 » |
| ESP32 n°3 | Client MQTT | XX:XX:XX:XX:XX:XX | xxx.xxx.xxx.xxx | « ESP3 » |

> Comment on les a obtenues : MAC des ESP32 avec le sketch du tutoriel *esp32-mac-address* (Serial Monitor) · IP des ESP32 avec *esp32GetIpAddress* · IP et MAC WiFi de la RaspPi avec `ip a` (interface `wlan0`, lignes `inet` et `link/ether`).

## 3. Ce qui a été réalisé
- Installation du board « DFRobot FireBeetle ESP32 » dans l'IDE Arduino (tutoriel fourni)
- Programmation des ESP32 sur breadboard (VSCode/PlatformIO ou Arduino) : LED, bouton poussoir, capteur de température
- Vérification que les 3 ESP32 fonctionnent
- Installation de Linux sur la Raspberry Pi

## 4. Résultats des tests
| Test | Résultat attendu | Résultat obtenu | ✅/❌ |
|---|---|---|---|
| LED clignote | ……… | ……… | |
| Bouton poussoir lu sur le Serial Monitor | ……… | ……… | |
| Capteur de température | valeur cohérente (°C) | ……… | |

## 5. Problèmes rencontrés et solutions
- ……… → ………

## 6. Photos du montage
*(Photo à ajouter si besoin)*
