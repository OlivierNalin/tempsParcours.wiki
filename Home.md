
# Enregistrer les temps de parcours de Google

Les utilisateurs de Google Map peuvent connaître le temps de parcours pour aller d’un point à un autre, points sélectionnés sur une carte, en fonction des conditions de circulation actuelles. La méthode de calcul de Google n’est pas connues, mais la fiabilité de la prévision est considérée comme bonne, car Google peut s’appuyer sur une large base d’utilisateurs.

J’explique ici une méthode pour automatiser l’interrogation de Google Maps sur les temps de parcours grâce à l’API « Distance Matrix » . Plus précisément, il s’agit de mettre en place une procédure qui interrogera Google sur un temps de parcours, tous les jours, toutes les 6 minutes, de 6h à 10h.

Pour chacune des étapes, je renverrai vers l’interface (console) et la documentation de Google Cloud qui est bien faite.

L’aide que le lecteur trouvera ici consiste à se voir guidé, pour ne pas se perdre dans la profusion de la documentation de Google Cloud.
