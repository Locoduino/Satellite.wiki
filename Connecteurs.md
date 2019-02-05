# Les connecteurs et les straps

La carte Satellite V2 possède 6 connecteurs 5 broches pour des servomoteurs, identifiés par les marques S0 à S5, 8 connecteurs pour des détecteurs, identifiés par les marques D0 à D7 et 5 connecteurs pour les feux de signalisation.

## Les connecteurs servomoteurs

En partant de la marque, les broches sont les suivantes&nbsp;:

- **GND**
- **5V**
- signal de commande (**S**)
- fin de course 1 (**FDC1**)
- fin de course 2 (**FDC2**)

Si le fin de course *x* détecte que le servo est en butée, il doit connecter FDC*x* à GND, sinon FDC*x* est laissé en l'air. FDC1 et FDC2 sont connectés à une broche analogique de l'Arduino Nano via le circuit suivant&nbsp;: