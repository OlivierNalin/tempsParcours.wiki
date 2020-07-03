Je renvoie le lecteur à cette référence (https://openclassrooms.com/fr/courses/235344-apprenez-a-programmer-en-python) pour découvrir comment écrire et faire tourner un programme en python. Vous pouvez essayer de suivre les instructions ci-dessous, sans rien connaître de Python, mais c’est peut être l’occasion de découvrir cet outil très polyvalent.
## Création d'une « instance » de Google Compute engine
Pour que le programme tourne tous les jours, quoi qu’il arrive, nous allons utiliser une « instance » de Google Compute engine. Une instance est une machine virtuelle à laquelle on a accès à distance. On peut choisir parmi de nombreux systèmes d’exploitation (Windows, Linux …) et j’ai choisi Linux Ubuntu 18.

Dans la Google console, il faut, par le menu en haut à gauche, aller à la page : Compute Engine /  Instances de VM https://console.cloud.google.com/compute  

Si votre projet est bien sélectionné et que vous lui avez associé un compte de facturation, il devrait vous être proposé (sous la barre bleue) de « créer une instance ». Cliquer sur le bouton. Cela vous mène sur la page de paramétrage de l’instance.

Il faut lui donner un nom, en minuscules, je l’ai appelé `temps`.

Pour la suite, je vous suggère de conserver toutes les options par défaut, sauf pour :
* le type de machine : f1-micro
* le disque de démarrage :  choisissez Ubuntu 18
* le pare feux :  cocher les cases requêtes HTTP et HTTPS.

Une fois l’instance créée, vous pouvez y avoir accès en ouvrant une fenêtre SSH depuis la console.

Tout cela est aussi expliqué ici, https://cloud.google.com/compute/docs/quickstart-linux?hl=fr, avec des images, mais des choix légèrement différents.

Depuis la page https://console.cloud.google.com/compute/instances vous pouvez aussi cliquer en haut à gauche sur « apprendre » pour faire apparaître un  guide.

Le bouton SSH qui permet d’ouvrir un « terminal » sur l’instance se trouve sur la ligne qui porte le nom de votre instance, dans la colonne : Connecter.

La fenêtre qui s’ouvre ("terminal") permet de lancer des commandes dans l'instance.

La roue dentée, en haut à droite de la fenêtre, donne accès à un menu qui permet notamment de transférer des fichiers entre l’instance et votre ordinateur (« importer » vers l’instance ; « télécharger » vers l’ordinateur).
On utilisera cette fonction pour importer un programme python vers l’instance puis pour récupérer le fichier (`RsFile.csv`) des données enregistrées.

Il est aussi possible d’utiliser Ctr-C et Ctr-V pour copier ou coller du texte dans le terminal.

## Programme python
Passons maintenant au programme python lui-même.

Vous trouverez ici  ( [https://github.com/OlivierNalin/tempsParcours/blob/master/tempsParcours.py](https://github.com/OlivierNalin/tempsParcours/blob/master/tempsParcours.py))  un exemple de programme que vous pouvez recopier pour l’adapter.

Un programme se présente comme un fichier texte que l’on peut éditer avec un éditeur ordinaire (Si vous pratiquez Python, vous utilisez sans doute un « environnement de développement intégré », abrégé IDE en anglais, mais cela n’est pas indispensable). 

Si vous ne cherchez pas à en savoir plus, il vous suffit de recopie le fichier et de remplacer les coordonnées des origines et destinations et la clé d’API par vos propres choix.
## Lancement du programme sur l’instance
Pour que le programme « tourne sur l’instance « temps », il faut dans un premier temps importer le fichier `tempsParcours.py` que vous avez adapté.

Ensuite, sur la ligne de commande du terminal, copiez `python3  tempsParcours.py` .

Le programme se lance et inscrit les résultats dans le fichiers de sortie, `RsFile.csv`.

Chaque enregistrement comporte 3 champs : identifiant de l'OD, temps en seconde, horodatage de la mesure.

##  Lancement automatique
Linux permet de programmer le lancement d'un programme grâce au fichier `crontab` (voir ici :[http://hardware-libre.fr/2014/03/8-exemples-pour-maitriser-linux-cron/](http://hardware-libre.fr/2014/03/8-exemples-pour-maitriser-linux-cron/))

Pour éditer ce fichier, il faut entrer la commande :`crontab -e`  qui ouvre un fichier dans un éditeur de texte (L'éditeur "nano" est plus facile que "vim" si vous n'avez jamais pratiqué ces éditeurs).

Il faut écrire la ligne : `*/6 6-9 * * * python3  tempsParcours.py` 

Puis sortir (Ctr-X avec l'éditeur nano)  et enregistrer.

* */6 veut dire "toutes les 6 minutes"
* 6-9 veut dire pour les heures de 6 à 9
* les autres '*' veulent dire tous les jours et tous les mois

