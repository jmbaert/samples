# Datasheet — Module d’affichage 3,2″ ESP32-32E

> Document technique établi à partir de la [page produit LCD Wiki](https://www.lcdwiki.com/3.2inch_ESP32-32E_Display). Il ne remplace pas le schéma électrique, les dessins dimensionnels ni les datasheets des composants.

## 1. Identification

| Élément | Description |
|---|---|
| Module | Module d’affichage 3,2″ avec contrôleur ESP32-32E |
| Variante avec tactile | `E32R32P`, écran tactile résistif |
| Variante sans tactile | `E32N32P` |
| Contrôleur principal | ESP32-32E, ESP32-D0WD-V3 |
| Contrôleur LCD | ST7789P3 |
| Contrôleur tactile | XPT2046 |
| Alimentation du module | 5,0 V via USB-C |
| Batterie compatible | Li-polymère 3,7 V, avec gestion de charge embarquée |

### Caractéristiques de l’ESP32-32E

| Élément | Valeur |
|---|---|
| CPU | Xtensa dual-core 32 bits LX6 |
| Fréquence maximale | 240 MHz |
| Mémoire | 448 Kio de ROM, 520 Kio de SRAM, 16 Kio de SRAM RTC |
| Flash externe | 4 Mio QSPI |
| Wi-Fi | 2,4 GHz, 802.11b/g/n |
| Bluetooth | Bluetooth 4.2 BR/EDR et Bluetooth Low Energy |
| Tension de fonctionnement de l’ESP32 | 3,0 à 3,6 V |
| Température de fonctionnement de l’ESP32 | −40 à 85 °C |

## 2. Fonctionnalités

- Écran couleur IPS TFT de 3,2 pouces en définition 240 × 320.
- Interface LCD SPI 4 fils vers l’ESP32.
- Couleurs jusqu’à 262 000 avec RGB666 ; format courant RGB565 sur 65 000 couleurs.
- Rétroéclairage blanc à LED.
- Écran tactile résistif XPT2046 sur la variante `E32R32P`.
- Lecteur de carte microSD.
- Sortie audio avec amplificateur et connecteur haut-parleur.
- LED RVB commandable par GPIO.
- Programmation et alimentation via USB-C.
- Port série de debug via connecteur 1,25 mm 4 points.
- Entrée Li-polymère 3,7 V avec circuit de gestion de charge.
- Connecteurs d’extension SPI, I2C et entrées analogiques/numériques.

## 3. Caractéristiques électriques

### Alimentation et consommation

| Élément | Valeur publiée |
|---|---|
| Tension de travail du module | 5,0 V |
| Courant du rétroéclairage | 106 mA |
| Puissance, affichage seul | 0,8 W |
| Courant total, ESP32 au reset | 40 *(unité non précisée)* |
| Courant total, affichage seul | 160 *(unité non précisée)* |
| Courant total, affichage + haut-parleur + charge batterie | 510 *(unité non précisée)* |

> Les unités des trois courants totaux ne sont pas explicitées sur la page source. Le contexte suggère des mA, mais cette interprétation doit être confirmée avant un dimensionnement électrique.

**Précaution :** ne pas appliquer la tension d’alimentation de 5 V du module sur les GPIO de l’ESP32. La page ne précise pas les niveaux logiques de tous les connecteurs externes ; vérifier le schéma avant toute interface externe.

### Charge de la batterie

| Élément | Valeur publiée |
|---|---|
| Tension de charge | 4,2 à 6,5 V ; typique 5 V |
| Courant de charge maximal | 500 *(unité non précisée)* |
| Courant de charge du module | 290 *(unité non précisée)* |
| Tension de saturation publiée | 4,24 V |
| Température maximale pendant la charge | 62 °C pour le module |
| Batterie recommandée | Li-polymère 3,7 V |

Ces valeurs sont des données produit et non des limites absolues. Pour tout montage de charge, se référer au schéma et à la datasheet du circuit TP4054. Respecter la polarité du connecteur batterie 1,25 mm 2 points.

## 4. Caractéristiques de l’affichage

| Élément | Valeur |
|---|---|
| Taille | 3,2 pouces |
| Type de dalle | IPS TFT |
| Définition | 240 × 320 pixels |
| Zone active | 48,60 × 64,80 mm |
| Taille d’un pixel | 0,2025 × 0,2025 mm |
| Contrôleur | ST7789P3 |
| Interface | SPI 4 fils |
| Profondeur couleur maximale | RGB666, 262 000 couleurs |
| Profondeur couleur courante | RGB565, 65 000 couleurs |
| Luminosité typique | 300 cd/m² |
| Rétroéclairage | 6 LED blanches |
| Fonctionnement | −20 à 60 °C |
| Stockage | −30 à 70 °C |

## 5. Écran tactile résistif

Uniquement pour la variante `E32R32P`.

| Élément | Valeur |
|---|---|
| Type | Tactile résistif |
| Contrôleur | XPT2046 |
| Définition | 240 × 320 |
| Zone visuelle | 50,60 × 66,80 mm |
| Interface | SPI |
| Construction | Film ITO + verre ITO |
| Fonctionnement | −10 à 60 °C |
| Stockage | −20 à 70 °C |

Un étalonnage logiciel est nécessaire pour obtenir des coordonnées exactes.

## 6. Dimensions et masse

| Élément | Dimensions |
|---|---|
| Dalle LCD | 55,04 ± 0,2 × 77,70 ± 0,2 × 2,4 ± 0,1 mm |
| Tactile | 54,64 ± 0,2 × 77,30 ± 0,2 × 1,20 ± 0,1 mm |
| Module avec tactile | 55,04 × 93,70 × 5,70 mm |
| Module sans tactile | 55,04 × 93,70 × 4,50 mm |

Les dimensions de la dalle et du tactile excluent les câblages et l’adhésif de fixation. La masse indiquée avec emballage est de 103 g pour `E32R32P` et 90 g pour `E32N32P`.

## 7. Affectation des GPIO ESP32

### 7.1 Afficheur LCD

| GPIO | Signal | Niveau ou remarque |
|---|---|---|
| IO15 | Sélection LCD, chip select | Actif à l’état bas |
| IO2 | Sélection commande/donnée | Haut : donnée ; bas : commande |
| IO14 | Horloge SPI | Bus partagé avec le tactile |
| IO13 | Données SPI vers l’afficheur, MOSI | Bus partagé avec le tactile |
| IO12 | Données SPI depuis l’afficheur, MISO | Bus partagé avec le tactile |
| EN | Reset LCD et ESP32 | Actif à l’état bas, signal partagé |
| IO27 | Rétroéclairage | Haut : allumé ; bas : éteint |

### 7.2 Tactile résistif

| GPIO | Signal | Niveau ou remarque |
|---|---|---|
| IO14 | Horloge SPI | Partagée avec le LCD |
| IO13 | MOSI | Partagée avec le LCD |
| IO12 | MISO | Partagée avec le LCD |
| IO33 | Sélection du XPT2046 | Actif à l’état bas |
| IO36 | Interruption tactile | Niveau bas indiqué lors d’un tactile |

### 7.3 LED RVB

| GPIO | Couleur | Fonctionnement |
|---|---|---|
| IO22 | Rouge | Anode commune ; GPIO bas : allumée |
| IO16 | Vert | Anode commune ; GPIO bas : allumée |
| IO17 | Bleu | Anode commune ; GPIO bas : allumée |

Les trois commandes sont actives à l’état bas.

### 7.4 Carte microSD

| GPIO | Signal | Remarque |
|---|---|---|
| IO5 | Sélection de la carte | Actif à l’état bas |
| IO23 | MOSI | Partagé avec le périphérique SPI externe |
| IO18 | Horloge SPI | Partagée avec le périphérique SPI externe |
| IO19 | MISO | Partagée avec le périphérique SPI externe |

### 7.5 Audio

| GPIO | Signal | Niveau ou remarque |
|---|---|---|
| IO4 | Validation audio | Bas : activé ; haut : désactivé |
| IO26 | Sortie DAC audio | Signal audio |

### 7.6 Boutons, port série et batterie

| GPIO | Signal | Remarque |
|---|---|---|
| IO0 | Bouton BOOT | Sélection du mode download |
| EN | Bouton RESET | Reset bas, partagé avec le LCD |
| IO3 | RXD0 | Réception UART0 |
| IO1 | TXD0 | Émission UART0 |
| IO34 | Mesure tension batterie | Entrée ADC, GPIO entrée uniquement |

### 7.7 Périphérique SPI externe

| GPIO | Signal | Remarque |
|---|---|---|
| IO21 | Sélection du périphérique SPI | Actif à l’état bas |
| IO18 | Horloge SPI | Partagée avec la microSD |
| IO19 | MISO | Partagée avec la microSD |
| IO23 | MOSI | Partagée avec la microSD |

### 7.8 Périphérique I2C externe

| GPIO | Signal |
|---|---|
| IO25 | Horloge I2C, SCL |
| IO32 | Données I2C, SDA |

### 7.9 Extension entrées uniquement

| GPIO | Utilisation |
|---|---|
| IO35 | Entrée uniquement |
| IO39 | Entrée uniquement |

Ces GPIO sont exposés sur un connecteur 1,25 mm 2 points.

## 8. Bus SPI et arbitration

### Bus LCD / tactile

- Horloge : IO14.
- MOSI : IO13.
- MISO : IO12.
- Chip select LCD : IO15.
- Chip select tactile : IO33.

### Bus microSD / SPI externe

- Horloge : IO18.
- MOSI : IO23.
- MISO : IO19.
- Chip select microSD : IO5.
- Chip select SPI externe : IO21.

Sur chaque bus, mettre au niveau inactif le chip select des périphériques non utilisés avant de communiquer avec un autre périphérique.

> Sur ESP32, IO0, IO2, IO5, IO12 et IO15 sont des GPIO de strapping. Leur niveau au reset doit être vérifié sur le schéma, en particulier pour IO12, avant de modifier ou d’ajouter des périphériques.

## 9. Connecteurs et commandes

| Interface | Description |
|---|---|
| USB-C | Alimentation 5 V et programmation de l’ESP32 |
| Port série 1,25 mm 4 points | Debug, download et communication ; adaptateur USB-UART externe requis |
| Batterie 1,25 mm 2 points | Batterie Li-polymère 3,7 V ; respecter la polarité |
| Haut-parleur 1,25 mm 2 points | Connexion du haut-parleur |
| Extension 1,25 mm 2 points | Entrées IO35 et IO39 |
| SPI externe 1,25 mm 4 points | Périphérique SPI sur IO18, IO19, IO21 et IO23 |
| I2C externe 1,25 mm 4 points | Périphérique I2C sur IO25 et IO32 |
| BOOT | Entrée en mode download ou bouton utilisateur |
| RESET | Reset bas de l’ESP32 et du LCD |

Pour entrer en mode download avec BOOT : maintenir BOOT pendant la mise sous tension puis relâcher, ou maintenir BOOT, appuyer sur RESET, relâcher RESET puis relâcher BOOT. Le circuit de download USB-C peut entrer automatiquement en mode download.

## 10. Séquence de mise en route recommandée

1. Alimenter le module en 5 V via USB-C ou installer une batterie 3,7 V en respectant la polarité.
2. Programmer l’ESP32 via USB-C. Pour une liaison série externe, identifier les quatre points du connecteur 1,25 mm à l’aide du schéma.
3. Initialiser le LCD ST7789P3 avec IO14/IO13/IO12 comme bus SPI, IO15 en chip select, IO2 en commande/donnée, EN en reset et IO27 pour le rétroéclairage.
4. Sur `E32R32P`, initialiser le XPT2046 avec IO33 en chip select et IO36 en interruption, puis réaliser l’étalonnage tactile.
5. Pour la microSD, utiliser IO18/IO23/IO19 et IO5 en chip select. Isoler le périphérique SPI externe s’il n’est pas utilisé.
6. Commander la LED RVB avec des niveaux bas sur IO22, IO16 et IO17.
7. Activer l’audio avec IO4 à l’état bas et utiliser IO26 comme sortie DAC.
8. Pour la mesure batterie sur IO34, vérifier le diviseur de tension et son ratio sur le schéma avant de convertir la valeur ADC en volts.

## 11. Informations à confirmer avant une conception définitive

La page produit ne fournit pas les informations suivantes :

- Mode SPI et fréquence maximale du LCD, du tactile, de la microSD et du SPI externe.
- Séquence d’initialisation complète du ST7789P3, décalages d’adressage et gestion des rotations.
- Paramètres d’étalonnage et de fréquence SPI du XPT2046.
- Affectation exacte des points des connecteurs 1,25 mm.
- Interface SPI externe : la page mentionne aussi IIC dans son texte, alors que le tableau GPIO définit des signaux SPI ; vérifier le schéma.
- Niveaux logiques de tous les connecteurs externes.
- Unités des courants totaux et de charge publiés.
- Rapport du diviseur de mesure batterie sur IO34.
- Possibilité d’une modulation PWM du rétroéclairage sur IO27.
- Plage de température garantie pour le module complet.

Consulter en priorité le schéma électrique, les dessins dimensionnels et les datasheets ST7789P3, XPT2046, ESP32-32E, TP4054, ME6217, FM8002E et CH340C.

## 12. Source

- [LCD Wiki — 3.2inch ESP32-32E Display](https://www.lcdwiki.com/3.2inch_ESP32-32E_Display)
