La carte d'extension DETCU-B1-I4 met un œuvre 4 détections par consommation de courant selon la méthode classique&nbsp;: l'alimentation DCC passe pas deux paires de deux diodes en série et tête bêche. Un optocoupleur à   entrée AC prend place aux bornes de ce montage. Si un courant circule dans l'alimentation DCC du fait d'un véhicule sur la voie, une tension égale à deux fois la tension de seuil de la diode s'établie en entrée de l'optocoupleur et rend le phototransistor de sortie passant.

4 montages identiques sont présents sur la carte. Ils sont connectés à un ATTiny x4 qui se charge d'échantillonner  les informations envoyées par les détecteurs. Le logiciel filtre les parasites et signale un changement via une interruption.

- Cette carte d'extension nécessite de savoir programmer un ATTiny x4 (24, 44 ou 84).
- Les diodes sont en boitier CMS DO-214-AC