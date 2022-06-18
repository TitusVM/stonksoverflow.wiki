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
## Page d'acceuil
Lorsqu'on ouvre le lien sur la [VM](http://157.26.77.160/php/) on retrouve un affichage semblable à celui-ci :

![image](uploads/f081f922e0b6453528dc1f531a36cf7d/image.png)

On peut sélectionner une question en cliquant sur son titre, ceci affichera la question et les commentaires et réponses associés :

![image](uploads/739054c44e348edad80a0abfaec2c4b9/image.png)

Pour poser une question il suffit d'actionner le bouton "Ask a question". Si on n'est pas connecté, cela demandera la connexion avec un compte.

## Login
La vue du login ressemble à ceci :

![image](uploads/8489db884dfe7d7c101563d966e9863d/image.png)

Il suffit d'entrer son nom d'utilisateur et son mot-de-passe pour se connecter.

## Création de compte
Sur l'écran de login, actionner le bouton "New Account" qui amènera à un affichage comme celui ci :

![image](uploads/6f180316727340e334cd73368df4f08d/image.png)

Il suffit alors d'entrer un nouveau nom d'utilisateur et deux fois le même mot-de-passe pour créer un compte.

## Les posts d'un utilisateur

![image](uploads/a772921f5748156ed0b0aefedb903e62/image.png)

Cet affichage permet d'avoir une vue globale de tous les posts d'un utilisateur connecté. Pour modifier, sélectionner le lien stylo à droite d'un post.

## Poser une question
Si un utilisateur est connecté, il peut alors poser une question en sélectionnant l'option "Ask a question" dans la barre de sélection. Il sera amené vers l'affichage suivant :

![image](uploads/70dca719af3ae6b67095e794ad28e3b4/image.png)

Il suffit alors d'entrer un titre de question et une description détaillée de la question et d'actionner le bouton "Create a new Question" pour l'envoyer sur la base de données.

## Répondre et commenter
Pour répondre ou commenter un post, il suffit de cliquer sur les boutons "Comment" ou "Answer" qui découvriront un espace pour répondre ou commenter. Ceci ressembl à la capture suivante :

![image](uploads/f465f9b63096205e6a4a11f2b255daab/image.png)

De même pour répondre :

![image](uploads/34b8ec6e5ee68ba5c1b34dc3153ab116/image.png)


## Édition d'un post
Après avoir cliqué sur le stylo bleu dans la séction "My Posts" on est amené sur une page dédiée d'édition qui ressemble à ceci :
### Questions
![image](uploads/1138935fa1fcec9c179b04accdbd1b43/image.png)
### Answers
![image](uploads/8ea6a8ec0a934145dc83e080d6bc9a4f/image.png)
### Comments
![image](uploads/553de2c95aa4ec275ab0c95e6a871c58/image.png)

Il suffit alors de cliquer sur "Submit" pour confirmer l'édition.


