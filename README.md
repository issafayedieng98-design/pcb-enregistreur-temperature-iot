# Enregistreur de Température IoT — ESP32 Wi-Fi & Bluetooth

Carte PCB sur mesure conçue sous **KiCad 8** — enregistreur de température autonome avec connectivité Wi-Fi/BLE, stockage sur carte microSD et alimentation via USB-C.

## Objectif

Concevoir une carte compacte permettant l'acquisition, l'horodatage et le stockage de données de température, avec transmission sans fil (Wi-Fi / BLE) via un ESP32.

## Caractéristiques

- MCU **ESP32** (Wi-Fi + Bluetooth)
- Capteur de température intégré
- Stockage des données sur **carte microSD**
- Alimentation **USB-C**
- Schéma hiérarchique multi-feuilles (MCU / Capteur-SD / Alimentation)
- Bibliothèques de symboles et empreintes personnalisées
- PCB 2 couches — Gerbers prêts fabrication

## Stack technique

![KiCad](https://img.shields.io/badge/KiCad_8-314CB0?style=flat&logo=kicad&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-Wi--Fi_%2B_BLE-red?style=flat)
![PCB](https://img.shields.io/badge/PCB-2_couches-green?style=flat)
![USB-C](https://img.shields.io/badge/Alimentation-USB--C-black?style=flat)

## Structure du projet

| Fichier | Description |
|---|---|
| `enregistreur-temperature-iot.kicad_pro` | Fichier projet KiCad |
| `enregistreur-temperature-iot.kicad_sch` | Schéma principal (hiérarchique) |
| `microcontroleur.kicad_sch` | Sous-schéma — MCU ESP32 |
| `capteur-stockage.kicad_sch` | Sous-schéma — Capteur température + microSD |
| `alimentation-usb.kicad_sch` | Sous-schéma — Alimentation USB-C |
| `enregistreur-temperature-iot.kicad_pcb` | Routage PCB |
| `lib/` | Symboles et empreintes personnalisés |

## Auteur

**Issa FAYE** — Ingénieur Électronique & Systèmes Embarqués  
[Portfolio](https://issa-faye-portfolio.netlify.app)
