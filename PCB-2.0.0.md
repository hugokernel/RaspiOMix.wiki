## Évolutions

Il s'agit en fait d'un tout nouveau PCB au format Raspberry Hat, voir présentation : http://www.digitalspirit.org/blog/index.php/post/2015/02/20/Des-nouvelles-de-RaspiO-Mix

* Format Raspberry Hat plus petit
* On passe de 4 à 8 entrées / sorties
* Le nombre d'entrées analogiques est doublé, passant ainsi à 8
* 3 connecteurs I2C sont disponibles (2 auparavant)
* Capteur I2C TMP10 (optionnel)

## Errata

* Les repères de résistances RA3 et RB3 sont inversés sur le PCB (solution: néant, ça ne pose pas de souci)
* La masse de IC5 n'est pas reliée à la masse générale du PCB (solution: relier via un strap les masses des condensateurs CA2 et CA6)

## Liste du matériel

Composants passifs :

| Nom | Valeur | Format | Quantité | Information |
|---|---|---|---|---|
| C1 | 220uf | Panasonic D | 1 ||
| C2, C3 | 1uf | 1411 | 2 | Tantale|
| C4, C5, C6, C7, C8, C9, C10, C11 | 100nf | 0805 | 8 ||
| CA0, CA1, CA2, CA3, CA4, CA5, CA6, CA7 | 100nf | 0805 | 8 (Optionnels) | |
| R1 | 330Ω | 0805 | 1 ||
| R2, R3 | 10kΩ | 0805 | 2 ||
| R4, R5 | 1kΩ | 0805 | 2 ||
| R6, R7 | 3k9Ω | 0805 | 2 ||
| RA0, RA1, RA2, RA3, RA4, RA5, RA6, RA7 | 10kΩ 0.1% | 0805 | 8 ||
| RB0, RB1, RB2, RB3, RB4, RB5, RB6, RB7 | 6.8kΩ 0.1% | 0805 | 8 ||


Composants actifs :

| Nom | Valeur | Format | Quantité | Information |
|---|---|---|---|---|
| IC1 | [TXS0108PWR](http://www.ti.com/lit/ds/symlink/txs0108e.pdf) | TSSOP20 | 1 | 8-Bit Bi-Directional Level Shifter |
| IC2 | [TXB0104PWR](http://www.ti.com/lit/ds/symlink/txb0104e.pdf) | TSSOP14 | 1 | 4-Bit Bi-Directional Level Shifter |
| IC3 | [DS1307](http://datasheets.maximintegrated.com/en/ds/DS1307.pdf) | SOIC-8 | 1 |  RTC Clock |
| IC4, IC5 | [MCP3424-E/SL](http://ww1.microchip.com/downloads/en/DeviceDoc/22088c.pdf) | SOP-14 | 2 | I2C Analog / Digital converter |
| IC6 | [TMP101](http://www.ti.com/lit/ds/symlink/tmp100.pdf) | SOT23-6 | 1 (Optionnel) | Digital temperature sensor |
| IC7 | EEPROM24 | SOIC8 | 1 (Optionnel) | |

Divers :

| Nom | Valeur | Format | Quantité | Information |
|---|---|---|---|---|
| Support CR1220 | CR1220 | CR1220 | 1 | CR1216/CR1220/CR1225 support |
| CR1220 | CR1220 | CR1220 | 1 | CR1216/CR1220/CR1225 12mm 3V lithium coin cell |
| J1 | JACK-PLUG0 | SPC4077 | 1 | DC power jack |
| POWER | Led verte | 0805 | 1 ||
| Q6 | 32.768kHz | TC26H | 1 ||
| SW1 | DIP | EDG-02 | 1 | Dip switch ||
| CON_xxx | Right angle | TWIG-4P | 20 ||
| Connecteur 40 | Droit | Connecteur droit 40 broches | 1 ||