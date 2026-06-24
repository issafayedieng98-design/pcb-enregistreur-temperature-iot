# PCB Enregistreur de Température IoT

Carte PCB sur mesure conçue sous **KiCad 8** — enregistreur de température autonome avec connectivité Wi-Fi/BLE, stockage sur carte SD et alimentation via USB-C.

## Caractéristiques

- MCU **ESP32** (Wi-Fi + Bluetooth)
- Capteur de température intégré
- Stockage données sur **carte micro SD**
- Alimentation **USB-C**
- Schéma hiérarchique multi-feuilles
- Bibliothèques de symboles et empreintes personnalisées

## Stack

![KiCad](https://img.shields.io/badge/KiCad-314CB0?style=flat&logo=kicad&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-Wi--Fi%20%2B%20BLE-red?style=flat)
![PCB](https://img.shields.io/badge/PCB-2%20couches-green?style=flat)
![USB-C](https://img.shields.io/badge/Alim-USB--C-black?style=flat)

## Structure du projet

| Fichier | Description |
|---|---|
| `pcb-enregistreur-temperature-iot.kicad_sch` | Schéma principal |
| `mcu.kicad_sch` | Sous-schéma MCU (ESP32) |
| `sd_sensor.kicad_sch` | Sous-schéma SD + capteur |
| `usb_power_supply.kicad_sch` | Sous-schéma alimentation USB-C |
| `pcb-enregistreur-temperature-iot.kicad_pcb` | Routage PCB |
| `lib/` | Symboles et empreintes personnalisés |

## Auteur

**Issa FAYE** — Ingénieur Électronique & Systèmes Embarqués  
[Portfolio](https://issafayedieng98-design.github.io)
