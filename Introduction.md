# Introduction

Le rôle des cartes Satellite est de fournir des fonctions utilisées en grand nombre sur les réseaux miniatures:

- La détection des trains;
- La manœuvre des aiguilles et de la signalisation mécanique;
- Les feux de signalisation.

Autant de Satellite que nécessaires sont implantés pour piloter les fonctions nécessaires sur le réseau. La communication avec le calculateur qui héberge le logiciel de pilotage est assurée par un bus CAN.

La carte satellite V2 est une évolution de la carte Satellite V1. Les objectifs sont :

- de diminuer la spécialisation ;
- d'augmenter la souplesse pour que la carte puisse s'adapter à un plus grand nombre de situations ;
- d'augmenter la modularité matérielle;
- de répondre à un manque de la V1, à savoir l'absence d'entrées pour les contacts de fin de course des aiguilles.

## Diminution de la spécialisation

Aucune électronique spécifique à un type de détection n'est implanté sur la carte. La carte seule est donc meilleure marché que la Satellite V1 qui intégrait une électronique de détection par consommation de courant.

## Augmentation de la souplesse

La carte Satellite V1 associait une broche de l'Arduino à une fonction de manière exclusive. ce n'est pas le cas de la Satellite V2 ou une broche est partagée entre plusieurs fonctions. Bien évidemment quand un Satellite V2 est configuré une des fonctions et une seule est choisie.

## Augmentation de la modularité matérielle

La carte Satellite V2 met en œuvre un système de cartes d'extension permettant de rajouter de l'électronique comme la détection par consommation par exemple.

## Ajout d'entrées pour les fins de course des servos

Une entrée pour la détection de fin de course a été ajoutée pour chacun des servos pilotés par la carte Satellite V2 

## Fonctions

La carte Satellite V2 permet de connecter :

- Jusqu'à 6 servomoteurs avec et sans détection de fin de course;
- Jusqu'à 15 LED pour la signalisation;
- Jusqu'à 8 détecteurs;
- Jusqu'à 4 cartes d'extension.

Evidemment on ne peut pas avoir simultanément 6 servomoteurs, 15 LED et 8 détecteurs. 

La carte Satellite V2 intègre un contrôleur CAN SPI MC2517FD de Microchip. 