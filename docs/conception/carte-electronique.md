---
layout: default
title: Carte électronique
parent: Conception
nav_order: 1
---

# Carte Électronique - Gameboy

## Rôle

Cette carte rassemble tout les composants électroniques utiles au bon fonctionnement de la gameboy. Elle agit aussi comme support à la plupart des composants qui sont brasé directement dessus. Des headers femelles sont utilisé pour connecter l'écran et l'ESP32 afin qu'ils soient interchangeable en cas de besoin.

{: .info}
> La carte telle que modélisée ci-dessous, la carte ne possède pas de pin I2C car ceux 

## Schéma

{% include kicad.html src="../assets/kicad/ecad-groupe_13.kicad_sch" %}

## PCB

{% include kicad.html src="../assets/kicad/ecad-groupe_13.kicad_pcb" %}


## Nomenclature

| Référence | Composant | Valeur / réf. exacte | Quantité |
|---|---|---|---|
| U1 | Microcontrôleur | XIAO-ESP32-S3 | 1 |
| R_SW2 - R_LED1 | Résistances SMD-1206 | 100 Ω - 150 Ω / Resistor_SMD:R_1206 | 2 |
| C1 | Condensateur SMD-1206 | 100nF / Capacitor_SMD:C_1206 | 1 |
|  