# Mini-projet Systèmes Embarqués Biomédicaux – Groupe ………

**Projet :** ……… (ex. surveillance des douleurs thoraciques / des troubles cognitifs)
**Membres :** ……… · ……… · ……… · ………

## Objectif du projet
En 3–4 phrases : quel problème de santé, quel patient, ce que mesure le système, ce qu'il affiche / déclenche.

## Architecture (figures imposées)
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

| Figure imposée | Notre réponse | État |
|---|---|---|
| Architecture PC / RaspPi / 3 ESP32 | voir [[TP1]] | ✅ / 🟡 / ❌ |
| Capteurs de santé | ……… | |
| Bus de communication entre 2 µC (I2C) | ESP32 n°1 maître ↔ ESP32 n°2 esclave | |
| TinyML | ……… | |

## Logbook
- [[TP1]] – Infrastructure : ESP32, Linux sur RaspPi, adresses MAC
- [[TP2]] – MQTT (Mosquitto) + Node-RED
- [[TP3]] – I2C entre deux ESP32 + capteurs biomédicaux
- [[TP4 Avancement projet|TP4-Avancement-projet]]
- [[Ressources]]
