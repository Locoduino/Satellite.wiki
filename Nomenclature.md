# Nomenclature des cartes d'extension

Une nomenclature a été mise en place pour les cartes d'extension sous la forme d'une série de lettres et de chiffres. Le nom d'une carte d'extension est de la forme:

**XXXXX-*ts*-*in***

XXXXX est un nom sur 5 caractères désignant la fonction de la carte. Par exemple DETCU pour Détecteur par Consommation Universel (analogique et DCC).

*t* est la taille de la carte dans la largeur du Satellite V2. Voir [la documentation sur les dimensions](Dimensions). Cela peut être:

- N (normal) pour la taille normale;
- B (big) pour la grande taille;
- H (huge) pour la très grande taille.

*s* est le nombre d'emplacements utilisés par la carte d'extension. Cela peut être 1, 2, 3 ou 4.

*i* est le type d'interface. Cela peut être:

- D pour *digital* (numérique);
- I pour I2C;
- S pour SPI.

*n* est le nombre de voies offertes par la carte d'extension.

Par exemple, **DETCU-B1-I4** désigne un détecteur d'occupation par consommation de grande taille qui occupe un emplacement et offrant 4 voies (donc 4 détecteurs) via l'interface I2C.