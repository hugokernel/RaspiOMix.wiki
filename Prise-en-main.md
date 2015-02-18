# Composition du kit RaspiO'Mix

* La carte RaspiO'Mix
* Le cable de liaison
* Une pile bouton

![La carte RaspiO'Mix](http://www.digitalspirit.org/blog/public/Raspiomix/.raspiomix_s.jpg?275713862868771264)
![Le cable de liaison RaspiO'Mix / RaspberryPi](http://www.digitalspirit.org/blog/public/Raspiomix/.Wire_for_Pi_s.jpg?2236088576377366321)
![CR1220](http://www.digitalspirit.org/blog/public/Raspiomix/.CR1220_sq.jpg?87081569364038054)

# Installation

## La pile bouton

Insérez la pile bouton dans le connecteur en respectant la polarité.

## Branchements

1. Branchez le cable de liaison sur la carte RaspiO'Mix
2. Branchez l'autre extrémité sur le RaspberryPi (attention au sens, aidez-vous de la photo ci-dessous)

![Branchement au RaspberryPi](http://www.digitalspirit.org/blog/public/Raspiomix/.raspiomix_action_m.jpg?693576676467096786)

## Alimentation

Maintenant que la carte RaspiO'Mix est branchée sur le RaspberryPi, vous avez 2 solutions pour alimenter cet ensemble :

- Alimentez directement votre RaspberryPi via le port microUsb comme habituellement : le RaspberryPi alimentera RaspiO'Mix
- Connectez une alimentation 5V au jack sur la carte RaspiO'Mix, la led verte s'allume : RaspiO'Mix alimentera le RaspberryPi.

# Premier pas

[Informations techniques 1.1.0](Informations-techniques-%281.1.0%29)

## Régler l'horloge temps réel

Traduit de [ Adafruit : Set RTC Time](http://learn.adafruit.com/adding-a-real-time-clock-to-raspberry-pi/set-rtc-time)

`sudo modprobe rtc-ds1307`

Si vous avez un RaspberryPi rev 1 :

`echo ds1307 0x68 | sudo tee /sys/class/i2c-adapter/i2c-0/new_device`

Si vous avez un RaspberryPi rev 2 :

`echo ds1307 0x68 | sudo tee /sys/class/i2c-adapter/i2c-1/new_device`

Lire l'horloge :

`sudo hwclock -r`

Écrire l'heure du système dans l'horloge :

`sudo hwclock -w`