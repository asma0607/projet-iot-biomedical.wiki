# TP2 – Broker MQTT (Mosquitto) + Node-RED, acquisition des capteurs via MQTT

**Date :** ../../2026 · **Répartition :** ……… (ESP32) · ……… (Raspberry Pi)

## 1. Côté Raspberry Pi
| Étape | Commande / action | Résultat |
|---|---|---|
| IP de la RaspPi | `ip a` | xxx.xxx.xxx.xxx |
| Activer SSH | `sudo service ssh start` | OK |
| Test réseau depuis le PC | `ping xxx.xxx.xxx.xxx` | réponses reçues ? |
| Connexion à distance | `ssh iot@xxx.xxx.xxx.xxx` (PowerShell ou kitty) | OK |
| Node-RED | guide *getting-started-node-red-raspberry-pi* + *NodeRED-setup* | accessible sur `http://<IP>:1880` |
| Mosquitto | guide *how-to-install-mosquitto-broker-on-raspberry-pi* (accès distant **sans** authentification) | écoute sur le port 1883 |

## 2. Côté ESP32
Code de départ : repository `TpMqttNodeRed` (lien Moodle) (Use this template), `TODO` complétés (SSID, mot de passe WiFi, IP du broker).

| Circuit | Dossier | ESP32 utilisé | Topic MQTT | Résultat |
|---|---|---|---|---|
| Bouton | `esp32Button/src` | ……… | ……… | |
| Température/humidité DHT11 | `esp32dht11/src` (lib « DHT sensor library » Adafruit) | ……… | ……… | |
| LED | `esp32led/src` | ……… | ……… | |

## 3. Flow Node-RED
*(Photo à ajouter si besoin)*
Expliquer en 2–3 lignes : nœuds `mqtt in` / `mqtt out`, adresse du broker mise à jour avec l'IP de la RaspPi, affichage dans le dashboard.

## 4. Tests et résultats
- Appui sur le bouton → message reçu dans Node-RED ? ………
- Valeurs DHT11 affichées ? ………
- LED commandée depuis Node-RED ? ………

## 5. Problèmes / solutions
- ……… → ………
