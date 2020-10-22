# Introduction
 Notre projet est de créer une porte coulissante connectée en Wi-Fi. La gestion des portes sera possible via une application mobile, contenant toutes les fonctionnalités nécessaire à son bon fonctionnement (ouverture/fermeture des portes, tags de porte, historique de fréquentation, ...)

Les différents User Stories ci-dessous vont expliquer les différents fonctionnalités possibles par et via cette porte.

# User Stories
## US n°1 : Inscription (Lucas)
En tant qu’utilisateur, je veux pouvoir me créer un compte sur l’application.
Lorsque j’ouvre l’application j'atterris sur l’écran de connexion sur lequel se trouve un bouton d’inscription me renvoyant sur formulaire me permettant de m’inscrire.

Dans ce formulaire je désire indiquer : 
* Nom
* Prénom
* Pseudo
* Téléphone
* Sexe
* Mon adresse mail
* Mon mot de passe
* La confirmation de mon mot de passe

Je veux aussi pouvoir visualiser mon mot de passe afin de vérifier que celui-ci est bon.

Finalement en cas de soucis dans le remplissage du formulaire, je veux que celui-ci nous prévienne (ex : mdp de confirmation non correct).

![Inscription](https://github.com/PastoriLucas/projetIntegrationGrp6/blob/master/Design/page_inscription.png)

## US n°2 : Connexion (Nathan)
En tant qu’utilisateur, je veux pouvoir me connecter à mon compte pour accéder aux fonctionnalités de l’application.

Démarrage de l’application: 
* Un formulaire de connexion avec adresse mail et mot de passe
* Un bouton de connexion. 
* Un bouton d’inscription pour un nouvel utilisateur
* Un bouton de récupération de mot de passe.

ÉTANT DONNÉ que je suis sur la page de connexion, QUAND je clique sur le bouton “connexion” et que les formulaires 'e-mail' et 'mot de passe' ne sont pas vides ALORS
1. L'application récupère la liste des utilisateurs dans la base de données (GET /users/*)
2. L'application vérifie la cohérence entre les données envoyées par le formulaire et les données récupérées dans la base de données.
* SI les données correspondent, l'application récupère toutes les données liées à l'utilisateur (GET /userDoors/:userId (userId a déjà été récupéré))
1. Les données récupérées sont stockées par l'application tant que la session utilisateur est ouverte.
* SI les données ne correspondent pas, l'application affiche un message sous le formulaire : 'E-mail ou mot de passe incorrect'.

ÉTANT DONNÉ que je suis sur la page de connexion, QUAND je clique sur le bouton “mot de passe oublié” ALORS j’arrive sur la page de récupération de mot de passe.

ÉTANT DONNÉ que je suis sur la page de connexion, QUAND je clique sur le bouton “Pas encore de compte ?” ALORS j’arrive sur la page d'inscription.

![Connexion](https://github.com/PastoriLucas/projetIntegrationGrp6/blob/master/Design/login_2.png)

## US n°3 : Réinitialisation de mot de passe
En tant qu’utilisateur, je veux pouvoir réinitialiser mon mot de passe en cas d’oubli. 
* Lors de la demande de connexion à l’entrée de l’application, un bouton “Réinitialiser mon mot de passe” doit me renvoyer vers une formulaire qui demande l’adresse mail de l’utilisateur. 
* Un mail sera ensuite envoyé à l’adresse mail correspondante, pour confirmer la demande de réinitialisation de mot de passe.
* Si la personne confirme via mail, l’application s’ouvrira avec un nouveau formulaire qui demandera 2 fois le nouveau mot de passe.


## US n°4 : Ajout d'une porte (Tom)
En tant qu’utilisateur, je souhaite pouvoir ajouter une porte via un id et un mot de passe.
* Une porte, lors de son intégration en base de données, se verra attribuer un ID ainsi qu’un mot de passe aléatoire.
* Ce mot de passe et cet ID seront communiqués à l’utilisateur qui a fait la demande de la porte.
* Dans le menu des navigations, l’utilisateur aura un onglet pour ajouter une porte.
* L’utilisateur pourra ensuite ajouter une porte via son ID et s’y connecter via son mot de passe attribué.

## US n°5 : Liste des portes (Damien)

En tant qu’utilisateur, je veux pouvoir avoir accès à la liste des portes pour lesquelles j’ai accès.
* Dans le menu de navigation, l’utilisateur aura un onglet “Mes portes” .
* Dans cet onglet, l’utilisateur pourra sélectionner une porte à l’aide tout d’abord d’un tag, qui va reprendre toutes les portes de la même maison. Et ensuite, il aura une liste déroulante des portes de cette maison.
* Lorsque l’utilisateur cliquera sur une des portes, il aura d’abord cela l'amènera sur une page contenant les informations de cette porte.
* Tout d’abord l'utilisateur aura l’information du statut de la porte, ouverte ou fermée.
* Ensuite, il aura accès au bouton “historique”
* Enfin, l’utilisateur aura accès à un bouton qui sera “ouvrir” ou “fermer” selon l’état de la porte.

![Liste porte](https://github.com/PastoriLucas/projetIntegrationGrp6/blob/master/Design/PORTES_sans_bouton.png)

## US n°6 : Ouverture et fermeture de porte (Gauthier)
En tant qu’utilisateur, je veux pouvoir ouvrir ou fermer une porte choisie à distance via l'application.
* Chaque porte a une lumière de couleur indiquant son état (ouverte, fermée).
* Un bouton sur chaque porte permettra de gérer l'ouverture ou la fermeture de celle-ci.
* L'utilisateur sera prévenu par un indice de couleur si une opération est déjà en cours. Le cas échéant, l'utilisateur ne pourra pas tenter d'ouvrir ou de fermer la porte.

![Ouverture porte](https://github.com/PastoriLucas/projetIntegrationGrp6/blob/master/Design/PORTES.png)

## US n°8 : Nom et tag des portes (Arnaud)
En tant qu’utilisateur, je veux pouvoir attribuer un nom propre ainsi qu’un tag à chaque porte enregistrée au sein de mon compte afin de la reconnaître.
- Sur la vue contenant les informations de la porte l’utilisateur aura accès à un bouton “paramètre”.
- Ce bouton dirigera l’utilisateur vers une vue lui permettant de modifier le tag, le nom ou la photo de la porte.
__________________________________________
- ÉTANT DONNÉ que je suis sur la page d'une porte, QUAND je clique sur le bouton “paramètres” ALORS j’arrive sur la page des paramètres.
- ÉTANT DONNÉ que je suis sur la page paramètre d'une porte et que j'ai modifier le nom, le tag de la porte QUAND je clique sur le bouton “sauvegarder” et que les données ont été envoyées sur la DB ALORS je reviens sur la vue de la porte en question.


## US n°8 : Suppression de porte
En tant qu’utilisateur, je veux pouvoir supprimer (une porte de ma liste afin de réduire le nombre de portes dans ma liste.)

## US n°9 : Historique de fréquentation d'un porte (Matthieu)
En tant qu’utilisateur, je veux pouvoir accéder à l’historique d’utilisation d’une porte afin d’être au courant des mouvements effectués
- L’historique contiendra l’heure à laquelle l’action a été réalisée
- L’historique contiendra le nom et le prénom de l’utilisateur ayant effectué l’action.
- L’historique contiendra l’action qui a été réalisée sur la porte (ouverture/fermeture)


Critères d'acceptance :
- Etant donné que je suis sur la page d'une porte, quand j'appuie sur le bouton 'Historique' de celle-ci, alors une page 'Historique' s'ouvrira .
- Étant donné que je suis sur la page historique d'une certaine porte, alors l'historique de cette porte s'affichera dans la page en question.
- Etant donné que je suis sur la page historique, alors je désire voir l'ensemble des heures auxquelles les actions ont été réalisées, le nom de l'utilisateur, et les différentes actions qui ont été réalisées.

## US n°10 : Modification des données personnelles
En tant qu’utilisateur, je veux pouvoir consulter et modifier mes données personnelles.
Une page “Mon compte” y serait dédiée. Elle reprendrait toutes les données de l’utilisateur (nom, prénom, mail, mdp,...) ainsi qu’un bouton permettant à l’utilisateur de modifier ses informations personnelles.




![Données personnelles](https://github.com/PastoriLucas/projetIntegrationGrp6/blob/master/Design/page_profil.png)

# Autres design

## Menu d'accueil

![Accueil](https://github.com/PastoriLucas/projetIntegrationGrp6/blob/master/Design/page_principale_3.png)

## Menu de navigation

![Menu de navigation](https://github.com/PastoriLucas/projetIntegrationGrp6/blob/master/Design/pavillon_gauche.png)


