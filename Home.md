### Description de la ressource

Cette ressource permet de récupérer le mot de passe associé à un nom d’utilisateur fourni en paramètre.  


### Endpoints associés et méthodes pour y accéder

- **Endpoint :** `/api/getPassword`  
- **Méthode HTTP :** `GET`  
- **Description :** Permet de récupérer le mot de passe associé à un utilisateur en passant son nom en paramètre dans la requête.


### Paramètres disponibles

- **username** (obligatoire) :  
  - **Type :** Chaîne de caractères  
  - **Description :** Le nom d’utilisateur dont on souhaite récupérer le mot de passe.


### Exemple de requête


```bash
http://rentease/api/getPassword?username=usernameExemple
```



### Exemple de réponse

Si l’utilisateur est trouvé, le serveur renvoie une réponse en JSON contenant le mot de passe :

```json
{
  "username": "usernameExemple",
  "password": "passwordExemple"
}
```

Si l’utilisateur n’est pas trouvé, une réponse d’erreur pourra être renvoyée, par exemple :

```json
{
  "error": "Utilisateur non trouvé"
}
```


