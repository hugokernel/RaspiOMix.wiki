## Liste du matériel

Même liste que pour la [1.0.1](PCB 1.0.1).

## Évolutions

* Les ports analogiques et numériques proposent désormais 2 signaux par connecteurs, ils sont mappés ainsi : sur AN0 : AN0 et AN1, sur AN1 : AN1 et AN2, sur AN2 : AN2 et AN3, AN3 : AN3 et AN0, et sur IO0 : IO0 et IO1, IO1 : IO1 et IO2, IO2 : IO2 et IO3, IO3 : IO3 et IO0
* Afin de bénéficier des fonctionnalités PWM de GPIO18 (P1-12), ce dernier est mappé sur IO0 et DIP0 vient sur GPIO04 (P1-07)
* Ajout de jumper dans le cas ou la batterie de l'horloge temps réel n'est pas utilisée
* Ajout de IO6 en direct (Attention : **non** compatible 5V)
