Cette page concernant la carte RaspiO'Mix+.

## Horloge temps réel

* Adresse I2C : 0x68

## Convertisseur analogique / numérique

* Adresse CAN0 I2C : 0x6E
* Adresse CAN1 I2C : 0x6A

Il est possible de changer l'adresse des convertisseurs analogiques / numériques sur le port I2C à l'aide des cavalier (jumper) sur circuit ADR0, ADR1, ADR2 et ADR3, voici la table permettant de sélectionner l'adresse : 

| Adr0 | Adr1 | Adresse I2C |
|---|---|---|
| 0 | 0 |  |
| 0 | Flottant |  |
| 0 | 1 |  |
| 1 | 0 |  |
| 1 | Flottant |  |
| 1 | 1 |  |
| Flottant | 0 |  |
| Flottant | 1 |  |
| Flottant | Flottant |  |

## Capteur de température TMP100 (optionnel)

* Adresse I2C : 0x4A