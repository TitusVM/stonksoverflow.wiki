# Suppression de questions ou réponses
## Le problème : 
que faire lorsque l'utilisateur souhaite supprimer un post qui a des réponses ou des commentaires ? 

## La solution : 
seul un modérateur ou admin a la possibilité de supprimer un post ayant des réponses ou des commentaires. Ceci permet une gestion plus efficace des posts et évite l'utilisation de suppression en cascade dans la base de données de post potentiellement pertinants.

# Edition de posts
## Le problème : 
un utilisateur peut éditer un de ses posts et remplacer le contenu par du contenu indésirable ou le modifier de manière irreconnaissable.

## La solution : 
la modération humaine devra se charger de vérifier les historiques de modification en cas de doutes.