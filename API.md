<h1>Documentation de l'API</h1>

<h2>Différentes requêtes</h2>

### GET - /listUsers
Permet de récupérer l'ensemble des utilisateurs

### GET - /listUsers/
/*Changer le nom (voir avec Lucas)*/
Paramètre : 
- Identifiant de l'utilisateur
Permet de récupérer un utilisateur à l'aide de son identifiant unique

### GET - /listTagByUser/
Paramètre : 
- Identifiant de l'utilisateur
Permet de récupérer l'ensemble des tags utilisés par un utilisateur à l'aide de son identifiant

### POST - /addUser/
Paramètres : 
- Identifiant de l'utilisateur
- Prénom
- Nom
- Sexe
- Mail
- Mot de passe

Permet d'ajouter un utilisateur lors de la création d'un compte

### GET - /listAccessByDoor/
Paramètre :
- Identifiant de la porte
Permet de récupérer l'ensemble des utilisateurs ayant accès à une certaine porte, dont l'identifiant unique est en paramètre

### GET - /listDoors/
Paramètre :
- Identifiant de la porte
DEMANDER A LUCAS

### GET - /listDoorsByTag/
Paramètre :
- Tag
Permet de récupérer l'ensemble des portes présentes dans le tag spécifié en paramètre

### GET - /listDoorsByTagAndUser/:tag/:user
Paramètres :
- Tag
- Identifiant de l'utilisateur
Permet de récupérer l'ensemble des portes présentes dans le tag spécifié en paramètre, propre à l'utilisateur spécifié en paramètre

### GET - /listHistoryByDoor/:door
Paramètre :
- Identifiant de la porte
Permet de récupérer l'historique d'une porte dont l'identifiant est spécifié en paramètre

### POST - /addDoor/
Paramètres :
- Identifiant de la porte
- Mot de passe
- Statut
Permet d'ajouter une porte lors de la création de celle-ci

### POST - /addAccess/
Paramètres :
- Identifiant de la porte
- Identifiant de l'utilisateur
- Tag attribué à la porte
- Surnom attribué à la porte dont l'identifiant est donnée en paramètre par l'utilisateur dont l'identifiant est donnée en paramètre

Permet d'ajouter l'accès d'un utilisateur à une porte, en lui donnant un tag ainsi qu'un nom particulier

### POST - /addHistory/:id/:door/:users/:moment/:action
Paramètres :
- Identifiant de la donnée d'historique
- Identifiant de la porte
- Identifiant de l'utilisateur
- Date et heure de l'action
- Action effectuée (booléen équivalent à l'ouverture ou la fermeture de la porte)

Permet d'ajouter un historique dès qu'une porte change de statut, pour savoir qui a ouvert/fermé une porte et quand











