# Documentation de l'API

## Requêtes 
### **GET** - /user/:id

Permet de récupérer toutes les informations liées à un utilisateur.

Paramètre : 
- Identifiant de l'utilisateur

### **GET** - /users/name

Permet de récupérer tous les noms et prénoms des utilisateurs.

Pas de paramètres.

### **GET** - /userConnection

Permet de vérifier l'existence de l'utilisateur qui souhaite se connecter.

Paramètres :
- Adresse mail
- Mot de passe

### **POST** - /newUsers
Permet d'ajouter un utilisateur à la base de données grâce aux données passées dans le formulaire d'inscription.

### GET - /access/:door
Paramètre : 
- Identifiant de la porte

Permet de récupérer l'ensemble des accès de la porte dont l'identifiant est spécifié en paramètres

### GET - /listTag (seulement chez Lucas et Tom pour l'instant)

Permet de récupérer la liste des tag sans double.

### GET - /door/:id
Paramètre : 
- Identifiant de la porte

Permet de récupérer les informations liées à la porte dont l'identifiant est spécifié en paramètres

### *POST - /door/check (Gauthier)*
Body :
- Identifiant de porte
- Mot de passe lié à la porte

Permet de savoir si la porte avec l'id donné existe bien avec le mot de passe fourni, ou si le mot de passe est mauvais, ou s'il n'existe pas de porte avec cet id.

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

### GET - /doorHistory/door/:doorId
Paramètres :
- Identifiant de la porte

Permet de récupérer l'historique de la porte dont l'identifiant est spécifié en paramètres

### GET - /doorHistory/user/:userId
Paramètres :
- Identifiant de l'utilisateur

Permet de récupérer les 3 portes les plus utilisées par l'utilisateur qui se connecte.


### POST - /newaccess

Permet d'ajouter dans la base de données un nouvel accès d'un utilisateur à une porte

### POST - /newdoor

Permet d'ajouter une porte à la base de données

### POST - /newhistory
Permet d'ajouter un historique contenant l'utilisateur, la porte, la date et l'action liés au changement d'état d'une porte

### POST - /changeDoorStatus/:doorId (uniquement chez Matthieu pour l'instant)
Paramètres :
- Identifiant de la porte

Permet de modifier l'état de la porte

