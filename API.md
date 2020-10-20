<h1>Documentation de l'API</h1>

<h2>Différentes requêtes</h2>

# Base de donnée

### GET - /user/:id
Paramètre : 
- Identifiant de l'utilisateur

Permet de récupérer toutes les données liées à l'utilisateur dont l'identifiant est spécifié en paramètre

### GET - /users

Permet de récupérer toutes les données liées à l'ensemble des utilisateurs

### POST - /newUser/:firstname/:lastname/:sexe/:mail/:password
Paramètres : 
- Prénom
- Nom
- Sexe
- Mail
- Mot de passe

Permet d'ajouter un utilisateur à la base de données

### GET - /access/:door
Paramètre : 
- Identifiant de la porte

Permet de récupérer l'ensemble des accès de la porte dont l'identifiant est spécifié en paramètres

### GET - /door/:id
Paramètre : 
- Identifiant de la porte

Permet de récupérer les informations liées à la porte dont l'identifiant est spécifié en paramètres

### GET - /doors

Permet de récupérer les informations liées à l'ensemble des portes


### GET - /doorTag/:tag
Paramètre :
- Nom du tag

Permet de récupérer l'ensemble des accès liés à un certain tag dont le nom est spécifié en paramètres

### GET - /doorTagUser/:tag/:users
Paramètres :
- Nom du tag
- Identifiant de l'utilisateur

Permet de récupérer l'ensemble des portes faisant partie du tag spécifié en paramètres, et dont le tag appartient à l'utilisateur spécifié en paramètres.

### GET - /userTag/:userId
Paramètre :
- Identifiant de l'utilisateur

Permet de récupérer l'ensemble des tag dont l'utilisateur spécifié en paramètres est propriétaire

### GET - /doorHistory/:doorId
Paramètres :
- Identifiant de la porte
Permet de récupérer l'historique de la porte dont l'identifiant est spécifié en paramètres

### POST - /newaccess/:doorId/:userId/:tag/:name
Paramètres :
- Identifiant de la porte
- Identifiant de l'utilisateur
- Nom du tag
- Surnom donné à la porte dont l'identifiant est spécifié en paramètres par l'utilisateur dont l'identifiant est spécifié en paramètres

Permet d'ajouter dans la base de données un nouvel accès d'un utilisateur à une porte

### POST - /newdoor/:password/:status
Paramètres :
- Mot de passe
- Statut

Permet d'ajouter une porte à la base de données

### POST - /newhistory/:doorId/:userId/:date/:action
Paramètres :
- Identifiant de la porte
- Identifiant de l'utilisateur
- Date et heure à laquelle la modification a été réalisée
- Booléen : Ouverture ou fermeture

Permet d'ajouter un historique contenant l'utilisateur, la porte, la date et l'action liés au changement d'état d'une porte

### POST - /changeDoorStatus/:doorId
Paramètres :
- Identifiant de la porte

Permet de modifier l'état de la porte

# Static

### GET - /listUsers/:id
Paramètre : 
- Identifiant de l'utilisateur

Permet de récupérer toutes les données à l'utilisateur dont l'identifiant est spécifié en paramètre

### POST - /addUser/:id/:firstname/:lastname/:sexe/:mail/:password'
Paramètres : 
- Prénom
- Nom
- Sexe
- Mail
- Mot de passe

Permet d'ajouter un utilisateur à la base de données

### GET - /listAccessByDoor/:DoorId
Paramètre : 
- Identifiant de la porte

Permet de récupérer l'ensemble des accès de la porte dont l'identifiant est spécifié en paramètres

### GET - /listDoors/:id
Paramètre : 
- Identifiant de la porte

Permet de récupérer les informations liées à la porte dont l'identifiant est spécifié en paramètres

### GET - /listDoorsByTag/:tag
Paramètre :
- Nom du tag

Permet de récupérer l'ensemble des accès liés à un certain tag dont le nom est spécifié en paramètres

### GET - /listDoorsByTagAndUser/:tag/:user
Paramètres :
- Nom du tag
- Identifiant de l'utilisateur

Permet de récupérer l'ensemble des portes faisant partie du tag spécifié en paramètres, et dont le tag appartient à l'utilisateur spécifié en paramètres.

### GET - /userTag/:userId
Paramètre :
- Identifiant de l'utilisateur

Permet de récupérer l'ensemble des tag dont l'utilisateur spécifié en paramètres est propriétaire

### GET - /listHistoryByDoor/:door
Paramètres :
- Identifiant de la porte
Permet de récupérer l'historique de la porte dont l'identifiant est spécifié en paramètres

### POST - /addAccess/:id/:user/:tag/:nickname
Paramètres :
- Identifiant de la porte
- Identifiant de l'utilisateur
- Nom du tag
- Surnom donné à la porte dont l'identifiant est spécifié en paramètres par l'utilisateur dont l'identifiant est spécifié en paramètres

Permet d'ajouter dans la base de données un nouvel accès d'un utilisateur à une porte

### POST - /addDoor/:id/:password/:statut
Paramètres :
- Mot de passe
- Statut

Permet d'ajouter une porte à la base de données

### POST - /addHistory/:id/:door/:users/:moment/:action
Paramètres :
- Identifiant de la porte
- Identifiant de l'utilisateur
- Date et heure à laquelle la modification a été réalisée
- Booléen : Ouverture ou fermeture

Permet d'ajouter un historique contenant l'utilisateur, la porte, la date et l'action liés au changement d'état d'une porte












