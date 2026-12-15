---
layout: default
nav_order: 2
title: Objectifs du projet
---

# Objectifs du projet

## Contexte

Le projet consiste à concevoir une console de jeu basée sur un microcontrôleur et à y faire fonctionner Pong. La carte électronique rassemble le microcontrôleur, l'écran et les commandes nécessaires au jeu.

## Problème et public cible

La console doit permettre de jouer à Pong avec des commandes physiques et un écran intégré, dans le format d'une console tenue à deux mains. Des fonctions additionnelles peuvent être ajoutés comme la possibilité de connecter des téléphones via un software de manettes virtuelles.

## Cahier des charges

Les exigences de conception de la carte sont reprises du [cahier des charges de conception KiCad](https://doc.makerspace-amiens.fr/workshops/microcontroleur/tutorials/conception-carte-kicad/?project=microcontroleur).

| Fonction | Critère | Niveau attendu | Flexibilité |
|---|---|---|---|
| FP1 : jouer à Pong | Le jeu s'affiche sur un écran TFT SPI et répond aux commandes des joueurs | Code compatible avec les composants et le brochage ci-dessous | F0 |
| FP2 : commandes joueur vs IA | Joystick analogique + boutons| Axes X/Y sur D0/D1 et bouton du joystick sur D2 | F0 |
| FP3 : commandes 2 joueurs | Joystick pour le joueur 1 et les deux boutons pour le joueur 2 | SW1 sur D5 et SW2 sur D6, chacun relié vers GND | F0 |
| FP4 : afficher le jeu | Écran TFT SPI avec connecteur 1 × 14 au pas de 2,54 mm | Brochage conforme au tableau ci-dessous | F0 |
| FC1 : exécuter le jeu | Microcontrôleur Seeed Studio XIAO ESP32S3 sur barrettes | Fonctionner avec les différents programmes | F0 |
| FC2 : alimenter la console | Alimentation par USB-C directement à l'ESP32 (pas d'alimentation externe), distribuée en 3,3 V | Joystick alimenté en 3,3 V ; condensateur de découplage prévu | F0 |
| FC3 : protéger et compléter les entrées/sorties | D6 protégée contre un appui pendant l'émission UART au démarrage ; boutons utilisant les résistances de tirage internes de l'ESP ; résistances de tirage I2C, résistance série de LED et condensateurs de découplage prévus et justifiés | Choix et valeurs documentés dans le schéma | F0 |
| FC4 : proposer une extension | Connecteur I2C 4 broches | 3V3, SDA (D3), SCL (D4), GND ; résistances de tirage prévues | F1 |
| FC5 : indiquer l'alimentation | LED témoin | LED allumée lorsque la carte est alimentée, avec résistance série adaptée à un courant de quelques mA sous 3,3 V | F1 |
| FC6 : respecter l'encombrement | Dimensions du PCB | 90 × 50 mm | F0 |
| FC7 : permettre la fixation | Trous de montage | 4 trous M3, un dans chaque coin | F0 |
| FC8 : respecter les contraintes de fabrication | Nombre de couches de cuivre | 2 couches (dessus et dessous), selon le cahier des charges lié | F0 |
| FC9 : respecter les règles de fabrication | Composants CMS, pistes, isolement et vias | Boîtiers CMS ≥ 1206 ; pistes ≥ 0,2 mm (plus larges pour l'alimentation) ; isolement ≥ 0,2 mm ; vias de 0,7 mm avec perçage de 0,3 mm | F0 |

### Brochage imposé

| Broche XIAO | Signal |
|---|---|
| D0 | Joystick, axe X |
| D1 | Joystick, axe Y |
| D2 | Joystick, bouton |
| D3 | I2C : SDA |
| D4 | I2C : SCL |
| D5 | Bouton SW1 |
| D6 | Bouton SW2 |
| D7 | Écran : RESET |
| D8 | Écran : DC |
| D9 | Écran : SCK |
| D10 | Écran : MOSI |

Le connecteur de l'écran suit le brochage du module TFT SPI 14 broches : VCC vers 3V3, GND vers GND, CS vers GND, RESET vers D7, DC vers D8, SDI/MOSI vers D10, SCK vers D9 et LED vers 3V3. SDO/MISO et les broches tactiles ne sont pas connectés.

**Écart constaté pendant le projet :** le cahier des charges lié impose deux couches, mais la validation du 1er décembre a demandé une reprise en une couche. La carte finale réalisée et validée le 3 décembre est en une seule couche ; cette différence est conservée ici pour distinguer l'exigence publiée du résultat validé.
