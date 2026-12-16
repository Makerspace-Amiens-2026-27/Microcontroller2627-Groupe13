---
layout: default
title: Carte du groupe
parent: Électronique
nav_order: 1
---

# Carte Électronique - Groupe 13

## Rôle

Cette carte rassemble tout les composants électroniques utiles au bon fonctionnement de la gameboy. Elle agit aussi comme support à la plupart des composants qui sont brasé directement dessus. Des headers femelles sont utilisé pour connecter l'écran et l'ESP32 afin qu'ils soient interchangeable en cas de besoin. Des headers mâles I2C (4 pins) sont prévue pour des extansions externes.

## Schéma

{% include kicad.html src="assets/kicad/ecad-groupe_13.kicad_sch" %}

## PCB

{% include kicad.html src="assets/kicad/ecad-groupe_13.kicad_pcb" %}


## Nomenclature

| Référence | Composant | Valeur / réf. exacte | Quantité |
|---|---|---|---|
| U1 | Microcontrôleur | XIAO-ESP32-S3 | 1 |
| R_SW2 - R_LED + R_SDA - R_SCL | Résistances SMD-1206 | 100 Ω - 150 Ω + 4.7kΩ / Resistor_SMD:R_1206 | 4 |
| C1-C2 | Condensateur SMD-1206 | 100nF / Capacitor_SMD:C_1206 | 2 |
| SW1-SW2 | Boutons poussoirs SMD-1206 KMR2 | SW_Push_KMR2 | 2 |
| D1 | LED SMD-1206 | LED_SMD:LED_1206 | 1 |
| Joystick | Joystick Sparkfun avec bouton de sélection | Sparkfun Thumb Joystick | 1 |
| J1 | Écran couleur TFT SPI (connecteur 1 × 14) | TFT SPI LCD ILI9341 14 pins 3,2 inch | 1 |
| J2 | Connecteur mâle I2C | Pin header male 01x04 2.54 mm | 1 |