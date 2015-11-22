_À partir de la version 2.0.0 du pcb, la carte RaspiO'Mix est nommée RaspiO'Mix+ (RaspiO'Mix Plus) en raison des nombreuses nouvelles fonctionnalités._

## Alimentation

* Tension : 5.0V ±5%
* Courant mini (sans RaspberryPi) : ~XXmA

## Entrées / Sorties

### Entrées / Sorties directes

| Nom | Mode « Board » | Mode « BCM » |
|---|---|---|---|
| IO0 | 12 | GPIO18 |
| IO1 | 11 | GPIO17 |
| IO2 | 13 | GPIO27 |
| IO3 | 15 | GPIO22 |
| IO4 | 35 | GPIO19 |
| IO5 | 33 | GPIO13 |
| IO6 | 31 | GPIO06 |
| IO7 | 29 | GPIO05 |

### Entrées / Sorties DIP

| Nom | Mode « Board » | Mode « BCM » |
|---|---|---|---|
| DIP0 | 7 | GPIO4 |
| DIP1 | 16 | GPIO23 |

## Horloge temps réel

* Adresse I2C : 0x68

## Convertisseur analogique / numérique

* Adresse CAN0 I2C : 0x6E (voir [Adresses sur le bus I2C](Adresses-sur-le-bus-I2C))
* Adresse CAN1 I2C : 0x6A (voir [Adresses sur le bus I2C](Adresses-sur-le-bus-I2C))
* Tension minimale : -0.4V
* Tension maximale : +5.4V

## Capteur de température TMP100 (optionnel)

* Adresse I2C : 0x4A