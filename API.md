# Documentation de l'API

## Requêtes 
### **GET** - /user/

Permet de récupérer toutes les informations liées à un utilisateur.

Paramètre : 
- Identifiant de l'utilisateur

### **GET** - /users/name

Permet de récupérer tous les noms et prénoms des utilisateurs.

Pas de paramètres.

### **GET** - /userConnection/

Permet de vérifier l'existence de l'utilisateur qui souhaite se connecter.

Paramètres :
- Adresse mail
- Mot de passe

### **POST** - /newUsers/

Permet d'ajouter un utilisateur à la base de données.

Paramètres :
- Prénom
- Nom
- Téléphone
- Sexe
- Mail
- Mot de passe

### **GET** - /userMail/

Permet de connaitre l'existence ou non de l'adresse mail

Paramètre : 
- Adresse mail

### **PATCH** - /access/update/

Permet de modifier les données d'un access.

Paramètres : 
- Identifiant de la porte
- Tag
- Nickname

### **POST** - /access/delete

Permet de supprimer un access

Paramètres : 
- Identifiant de la porte
- Identifiant de l'utilisateur

### **GET** - /listTag

Permet de récupérer l'ensemble des tags uniques (distincts)  

Pas de paramètres.

### **GET** - /doors

Permet de récupérer l'ensemble des portes

Pas de paramètres.

### **GET** - /door/

Permet de récupérer les informations liées à une certaine porte.

Paramètre : 
- Identifiant de la porte

### **POST** - /door/check/ (Gauthier)

Permet de savoir si : 
- Une certaine porte existe bien avec le mot de passe fourni
OU
- Le mot de passe est mauvais 
OU
- Il n'existe pas de porte avec cet id

Paramètres :
- Identifiant de la porte
- Mot de passe

### **PUT** - /doorStatus/

Permet de mettre à jour le statut d'une porte

Paramètres : 
- Identifiant de la porte
- Nouveau statut

### **GET** - /doorTag/

Permet de récupérer l'ensemble des access liés à un certain tag.

Paramètre :
- Nom du tag

### **GET** - /doorTagUser/

Permet de récupérer l'ensemble des portes faisant partie d'un certain tag, et dont le tag appartient à un certain utilisateur.

Paramètres :
- Nom du tag
- Identifiant de l'utilisateur

### **GET** - /userTag/

Permet de récupérer l'ensemble des tag dont un certain utilisateur est propriétaire.

Paramètre :
- Identifiant de l'utilisateur

### **GET** - /doorHistory/

Permet de récupérer l'historique d'une certaine porte.

Paramètres :
- Identifiant de la porte

### **GET** - /doorHistory/user/

Permet de récupérer les 3 portes les plus utilisées par un certain utilisateur.

Paramètre :
- Identifiant de l'utilisateur


### **POST** - /newaccess/

Permet d'ajouter un nouvel accès d'un certain utilisateur à une certaine porte.

Paramètres : 
- Identifiant de la porte
- Identifiant de l'utilisateur
- Tag
- Nickname

### **POST** - /newdoor/

Permet d'ajouter une porte à la base de données

Paramètres : 
- Mot de passe
- Statut

### **POST** - /newhistory/

Permet d'enregistrer tout changement d'état de la porte ainsi que toutes les informations liées.

Paramètres : 
- Identifiant de la porte
- Identifiant de l'utilisateur
- Date
- Action effectuée

### **PUT** - /resetPassword/

Permet de réinitialiser le mot de passe d'un utilisateur avec un nouveau mot de passe généré aléatoirement.

Paramètre :
- Adresse mail de l'utlisateur

