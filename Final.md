# Version finale

## Rapport d'avancement

Voici toutes les fonctionnalités réaliser :
* Header (menu haut)
* Footer (menu bas)
* Navigation de l'application
* Structure des différentes pages
* Affichage de la carte sur la page centrale.
* Utilisation d'une base de données :
  * Stocker les informations concernant les activités
  * Afficher les informations stockées
  * Ajouter de nouvelles informations _(utilisation d'un plugin pour récupéré les coordonnées a partir d'une adresse)_
* Fonctionnalité de recherche
* Ajout et complétations des activités _(complétations = ajout avis et photos et pouvoir modifier le prix)_
* Utilisation d'un capteur GPS
* Affichage des photos dans l'application _(image publique)_
* Conception du design de l'application 
* Bouton retour sur le detail de l'activité
* Ajout d’une carte dans la recherche
* Création et changement de l'icon de l'application 

A faire idéalement :   

* Pouvoir ajouter des photos de notre galerie photo a la base de donnée _(presque implémenter manque l'endroit ou stocker les images)_
* Ajouter tous ce qui est compte 
  * Inscription/connextion _(limité la création d'activité et la complétations aux personnes connecter)_
  * Gérer les activités créée _(supprimer ou modifier les activités)_
* Notification si la personne est proche d'une activité

## Tests d'utilisabilité

Nous avons réaliser des tests d'utilisabilité sur 5 personnes, le scénario et les question été identique, de même que les indications données si besoin.   
Dans le Scénario il y avait 5 tâches a réalise:   
### SEQ   
A la fin de chaque tâche on leur a poser la question "Dans l'ensemble, cette tâche était ..." est de noter entre 1 et 7 la complexité de réalisation de la tâche.   
Pour les 5 testeur nous avons eu des résultats similaires donc voici le résultat moyen de ce test :  
![image](https://github.com/user-attachments/assets/4bc44712-4bef-49f7-a54f-c229fdcb5dce)   
On peut voir que les 4 première tâches sont facile à réaliser alors que la cinquième tâches est un peu plus compliquer.  
On l'a aussi remarquer lors des tests car on du plus guider sur cette tâche que sur les autres.  
Cette tâches est celle de la création d'une nouvelle activité.

### SUS   
A la fin de notre scénario de tests on a poser une serie de 10 affirmations où il devait dire s'il sont d'accord avec l'affirmation sur une échelle de entre 1 et 5.  
Par la suite il est possible de calculer une score en focntion des réponse obtenue :   
Notre score moyen est de 84, ce qui est un bon score.  
Voici une courbe qui représente les differents score obtenue :   
![image](https://github.com/user-attachments/assets/2c5f2616-2fe1-4040-937d-25d21cb68736)

### Question

Nous avons aussi poser quelque question supplementaires a nos testeur.  
Donc les voici avec ce qu'on a pu en conclure : 

* Avez-vous trouvé l'application facile à utiliser ? Si non, quels aspects vous ont posé des difficultés ?
  * La plus grande difficulté pendant l’utilisation sur notre application, c’est l’absence de bouton retour.    

* Avez-vous rencontré des difficultés à trouver une fonctionnalité spécifique (par exemple, la recherche ou la création d'une activité) ?
  * C’est la création d’une activité qui a été le plus compliquer à trouver. Revoir le bouton pour plus de visibilité. Les autres fonctions plutôt bien trouver.

* Le processus de création d'une activité était-il clair et facile à suivre ? Y a-t-il des champs ou options que vous aimeriez ajouter ou modifier lors de la création d'une activité ?
  * Préciser la ville pour l’adresse pour la retrouver plus rapidement et on a décider de bloquer aux adresses canadiennes comme notre application doit rester centrer sur Chicoutimi

* Les informations sur une activité sont-elles complètes et bien présentées ? Si non, que manque-t-il ?
  * Le bouton modification d’une activité engendre une confusion, car l’utilisateur pense pouvoir modifier l’activité, par exemples l’adresse ou le nom alors qu’on peux juste ajouter un avis, des photos ou modifier le prix 

* L'apparence générale de l'application vous plaît-elle ?
  * Pas encore réalisée donc l’application n’est pas visuellement plaisante.

### Modification réaliser

* Ajout d'une fonctionnalité retour car il y a eu de remarque sur son absence 
* Enlever la barre android en dessous car pas ésthétique et pas pratique _(Déja prévu mais pas encore implémenter)_
* Préciser le ville et pays en indiquant l’adresse car il y eu des bug au niveau de l’adresse lors des test. _(limiter au adresse du canada)_
* Modifier les boutons modifier en completer l'activité car il y a eu des confusions sur la fonction du bouton.
* Ajout d’un carte dans la recherche car en recherchant il n'ont pas de repère visuel qui leur permet de situé l'activité.
* Ajout de champs requis dans l’ajout d’activité pour avoir le minimum d'information sur l'activité
