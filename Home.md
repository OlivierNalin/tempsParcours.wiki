
# Enregistrer les temps de parcours de Google

Les utilisateurs de Google Map peuvent connaître le temps de parcours pour aller d’un point à un autre, sélectionnés sur une carte, en fonction des conditions de circulation actuelles. La méthode de calcul de Google n’est pas connues mais la fiabilité de la prévision est considérée comme bonne, car Google peut s’appuyer sur une large base d’utilisateurs.

J’explique ici la méthode pour automatiser l’interrogation de Google Maps sur les temps de parcours grâce à l’API « Distance Matrix » . Plus précisément, il s’agit de mettre en place une procédure qui interrogera Google sur un temps de parcours, tous les jours, toutes les 6 minutes, de 6h à 10h.

Pour chacune des étapes, je renverrai vers l’interface (console) et la documentation du Google qui est très bien faite.

L’aide que le lecteur trouvera ici consiste à se voir guidé, pour ne pas se perdre dans la profusion de la documentation de Google Cloud.

## Créer un compte
La première chose à faire est de créer un compte Google. Si vous en avez déjà un vous pouvez l’utiliser ou créer un compte spécifique (https://myaccount.google.com/).
Ensuite, vous devez créer un compte sur la Google Cloud console (console.cloud.google.com).
Dans le cloud Google, les services sont organiser par « projets ».
Il faut donc créer un premier projet, ici :
 https://console.cloud.google.com/projectcreate
Il faut lui donner un nom, j’ai choisi MonProjet58.
Vous pouvez ignore le choix de la « zone » en laissant :  « Aucune organisation »
Clique sur le bouton « Créer ».
Sur le site, console.cloud.google.com, il est utile de connaître le bouton en haut, à gauche sur la barre bleu, qui permet d’accéder au menu et de passer d’une rubrique à gauche.
Quand vous travaillez à l’intérieur d’un projet, son nom s’affiche dans la barre bleue. (En cliquant sur le nom, on vous proposera de passer sur un autre projet ou d’en créer un nouveau mais ce n’est pas nécessaire pour l’instant). Si vous rencontrez des difficultés, vérifiez que le nom du projet apparaît bien dans la barre bleue.

## Compte de facturation
Il faut aussi créer un « compte de facturation » (console.cloud.google.com/billing) associé au projet.
Vous pouvez y accéder en passant par le menu et la rubrique « Facturation »
Même si vous avez l’intention de n’utiliser que des services gratuits, Google impose d’entrer dans la démarche de facturation et émet des facture à zéro euros.
Pour éviter les mauvaises surprises, si votre banque propose ce service, vous pouvez donner un numéro de carte bancaire « virtuelle », avec un montant maximal d’un euro.
Google attribue au nouveau compte un crédit de 300€ qui est largement suffisant pour le type d’utilisation envisagée.

## Activation de l’API  « Distance Matrix » et clé (key en anglais)
Pour compléter les informations données ici, vous pouvez aussi vous référer à la documentation officielle (en anglais) : https://developers.google.com/maps/documentation/distance-matrix

Pour utiliser une API, il faut au préalable l’activer ici :
https://console.cloud.google.com/apis/library/distance-matrix-backend.googleapis.com
Ensuite par le menu : API et Service/indentifiant , accédez à la page https://console.cloud.google.com/apis/credentials
Là ,vous pouvez générer une clé d’API et la recopier dans un endroit sûr.
Une clé ressemble à ça : AIzaSyBQ3bgPb3swNkmKosDPUuzglPUoQ0zlq70
Dans la suite, on remplacera le code de la clé par LaClé
Cette clé permet à Google de compter combien de fois vous utilisez l’API et de vous facturer en conséquence.
En plus des 300€ déjà évoqués, Google offre un crédit de 200€ par mois pour utiliser l’API « Distance Matrix » , vous pourrez consulter la documentation sur les tarifs mais c’est une peu compliqué. J’ai constaté que ce crédit de 200€ permettait de faire plus de 1000 interrogations par jour.
Vous pouvez tester votre clé en recopiant une URL dans la barre d’adresse de votre navigateur.
https://maps.googleapis.com/maps/api/distancematrix/json?&origins=43.337693,5.376957&destinations=43.348418,5.370695&key=LaClé

Cette URL est une requête HTTP de l’API « Distance Matrix »
« json » désigne le format du résultat.
Les points d’origine et de destination sont identifiés par leur coordonnées (latitude,longitude), par exemple : 43.337693,5.376957.
Quand vous cliquez sur un point de la carte, dans Google Maps, ces coordonnées apparaissent et il vous suffit de les recopier.
Il s’agit de la syntaxe classique d’une requête HTTP, les paramètres (Nom=Valeur) sont séparés par le caractère « & ».

Si cela fonctionne, le navigateur affichera une chaîne de caractères qui est la réponse au format json. Par exemple :

`
{
   "destination_addresses" : [ "135 Rue le Chatelier, 13015 Marseille, France" ],
   "origin_addresses" : [ "54 Boulevard Gay Lussac, 13014 Marseille, France" ],
   "rows" : [
      {
         "elements" : [
            {
               "distance" : {
                  "text" : "1,4 km",
                  "value" : 1350
               },
               "duration" : {
                  "text" : "1 minute",
                  "value" : 65
               },
               "status" : "OK"
            }
         ]
      }
   ],
   "status" : "OK"
}`


Dans le format json, les objets sont des structures emboîtées de dictionnaire et de tableaux.
Le temps de parcours, en seconde, qui nous intéresse se trouve là : rows / duration / value
Cette structure est adaptée à la lecture par un programme.

Nous verrons dans la suite comment écrire un programme en Python pour automatiser les interrogations.