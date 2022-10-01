# Velocity
Lors de la phase de conception du projet, les ambitions étaient relativement hautes. Les objectifs n'ont pas pu être complètement implémentés (comme par exemple le bouton upvote ainsi que la possibilité de marquer une réponse comme solution :white_check_mark:). De plus, certaines réflexions cruciales ont été omises lors de la conception (est-ce qu'une question a besoin d'un titre?), penser à des détails comme ce dernier est très important et aurait éventuellement pu rendre la réalisation beaucoup plus simple. Il faut être plus précis lors de la conception.

Si on prend en compte les remarques ci-dessus, le déroulé n'était quand-même tout sauf désagréable et stressant, on pourrait donc conclure que les prévisions et objectifs étaient plus ou moins adéquats. 


### Objectif principaux ==

* CRUD pour les questions #4 et #5 ==
    * Possibilité de créer, lire, modifier et supprimer des questions
    * Possibilité de créer, lire, modifier et supprimer des réponses qui appartiennent aux questions
    * On ne peut pas créer une réponse sans question associée
* Possibilité de se logger en temps qu'utilisateur #6 ==
    * Un utilisateur peut créer, modifier et supprimer une question
    * Un utilisateur doit être unique et ne peut pas modifier ou supprimer les questions d'autres utilisateurs
* Une question est visible pour n'importe quel utilisateur qu'il soit loggé ou non #7 ==
    * Si une question a plusieurs réponses, elles sont affichées et la meilleure réponse est marquée comme "Solution" (cette dernière pourrait par exemple être affichée au début de la liste de réponses)

### Objectifs secondaires ++

* Possibilité de rédiger les questions en format [markdown] (https://daringfireball.net/projects/markdown/syntax) #8 ++
    * Plus facile pour poster des snippets
* Une fonction upvote #9 ++
    * Possibilité de ":thumbsup:" ou ":thumbsdown:" une question ou une réponse 
    * Ceci pourrait affecter l'ordre dans lequel les questions/réponses sont affichées sur le site en général
    * Une réponse avec un certain nombre
* Sous-réponses/commentaires sous les questions/réponses ~~
* Fonctionnalité de tags/catégories à mettre lors de la création de fonction afin de pouvoir trier les thèmes des questions ++
* Fonction recherche pour retrouver des questions ++
* Page de Contact qui présente un formulaire mail pour contacter les développeurs ++

### Objectifs évolutifs ++

* Système de points pour gratifier les utilisateurs avec beaucoup de questions/réponses/commentaires "likées" ++
* Gamification du système de points (achievements et statut d'utilisateur en fonction du nombre de points ammassés) ++
* Avoir des threads de commentaires imbriqués ==


# Autodoc utilisant DocBlox
La classe AnswerController est documentée utilisant des blocks de documentation et le programme DocBlox pour générer automatiquement la documentation sous forme html. Cette documentation générée peut être trouvée en suivant le lien suivant : https://gitlab-etu.ing.he-arc.ch/titusvit.abele/stonksoverflow/-/blob/main/bin/AutoDoc.zip

En effet en clonant le repo [DocBlox](https://github.com/dzuelke/Docblox), il suffit de lancer la commande suivante pour générer la documentation des fichiers .php contenus dans le dossier source :

``` 
$ docblox.php run -d <SOURCE_DIRECTORY> -t <TARGET_DIRECTORY>
``` 

# Documentation Utilisateur
* [Documentation Utilisateur](https://gitlab-etu.ing.he-arc.ch/titusvit.abele/stonksoverflow/-/wikis/Documentation-Utilisateur)
