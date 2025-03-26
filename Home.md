
## 1. Authentification de l'utilisateur

Cette ressource permet de vérifier que le mot de passe fourni correspond bien au mot de passe enregistré pour l'utilisateur dans la base de données.

### Endpoint et Méthode

- **Endpoint :** `/api/authenticateUser`  
- **Méthode HTTP :** `GET`  
- **Description :** Vérifie l'authenticité d'un utilisateur en comparant le mot de passe fourni avec celui stocké dans la base de données.

### Paramètres disponibles

- **username** (obligatoire) :  
  - **Type :** Chaîne de caractères  
  - **Description :** Le nom d’utilisateur de l'utilisateur à authentifier.
- **password** (obligatoire) :  
  - **Type :** Chaîne de caractères  
  - **Description :** Le mot de passe fourni qui sera comparé au mot de passe enregistré dans la base de données.

### Exemple de requête

```bash
http://rentease/api/authenticateUser?username=usernameExemple&password=passwordExemple
```

### Exemple de réponse

Si l'utilisateur est trouvé et que le mot de passe correspond, le serveur renvoie :

```json
{
  "username": "usernameExemple",
  "authenticated": true,
  "message": "Authentification réussie"
}
```

Si le mot de passe ne correspond pas ou si l'utilisateur n'est pas trouvé, le serveur renvoie :

```json
{
  "username": "usernameExemple",
  "authenticated": false,
  "error": "Nom d'utilisateur ou mot de passe incorrect"
}
```

---

## 2. Récupération des dates d'arrivée et de départ du client de la location

Cette ressource permet, depuis le réseau Wi-Fi de la location, de récupérer la date d'arrivée et la date de départ du client en cours. La requête prend en paramètre la date actuelle (celle du jour) pour effectuer la comparaison avec la date stockée en base de données.

### Endpoint et Méthode

- **Endpoint :** `/api/getClientDates`  
- **Méthode HTTP :** `GET`  
- **Description :** Récupère la date d'arrivée et la date de sortie du client unique de la location. Le client n'a pas d'identifiant spécifique puisque l'accès se fait exclusivement via le Wi-Fi local.

### Paramètres disponibles

- **currentDate** (obligatoire) :  
  - **Type :** Chaîne de caractères (YYYY-MM-DD)  
  - **Description :** La date actuelle fournie dans la requête. Cette date est utilisée pour vérifier la période en cours et renvoyer les dates d'arrivée et de départ du client.

### Exemple de requête

```bash
http://rentease/api/getClientDates?currentDate=2025-04-01
```

### Exemple de réponse

Si le client est trouvé et que les dates sont récupérées avec succès, le serveur renvoie :

```json
{
  "arrivalDate": "2025-04-01",
  "departureDate": "2025-04-15"
}
```

Si aucune information n'est trouvée ou en cas d'erreur, le serveur renvoie :

```json
{
  "error": "Aucune information client trouvée pour la date fournie"
}
```

