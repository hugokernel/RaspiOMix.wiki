Cette page concerne la carte RaspiO'Mix+.

## Horloge temps réel

* Adresse I2C : 0x68

## Convertisseur analogique / numérique

* Adresse CAN0 I2C : 0x6E
* Adresse CAN1 I2C : 0x6A

Il est possible de changer l'adresse des convertisseurs analogiques / numériques sur le port I2C à l'aide des cavalier (jumper) sur circuit ADR0, ADR1, ADR2 et ADR3, voici la table permettant de sélectionner l'adresse : 

_En gras, vous apercevez les valeurs par défaut._

| Adr0 / Adr2 | Adr1 / Adr3 | Adresse I2C |
|---|---|---|
| 0 | 0 | 0x68 |
| 0 | Flottant | 0x69 |
| 0 | 1 | **0x6A** |
| 1 | 0 | 0x6C |
| 1 | Flottant | 0x6D |
| 1 | 1 | **0x6E** |
| Flottant | 0 | 0x6B |
| Flottant | 1 | 0x6F |
| Flottant | Flottant | 0x68 |

## Capteur de température TMP100 (optionnel)

* Adresse I2C : 0x4A