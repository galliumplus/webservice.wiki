## Ressources

### Application

Une application (ou « client ») qui interagit avec Gallium+.

Format :
```ts
type Client = {
	"id": int,
	"apiKey": string, // lecture seule
	"name": string,
	"allowed": int,
	"granted": int,
	"isEnabled": boolean,
	"hasAppAccess": boolean,
	"sameSignOn": null | {
		"signatureType": string, // lecture seule
		"scope": 0,
		"displayName": string | null,
		"redirectUrl": string,
		"logoUrl": string | null,
		"requiresApiKey": boolean // lecture seule
	}
}
```

## Requêtes

| *NOTE : Toutes les requêtes suivantes nécessitent d'être authentifié.* |
| ---------------------------------------------------------------------- |

### Récupérer toutes les applications

***Requête :***
  `GET /clients`

***Permissions nécessaires :***
  `MANAGE_CLIENTS`

***Réponse :***
  Une liste d'applications.
<details>
<summary>Exemple de réponse</summary>

```json
[
  {
    "id": 1,
	"apiKey": "DGoLKceBunvoBlJU22uv",
	"name": "Exemple",
	"allowed": 7,
	"granted": 0,
	"isEnabled": true,
	"hasAppAccess": false,
	"sameSignOn": null
  }
]
```
</details>

***

### Récupérer une application spécifique

***Requête :***
  `GET /clients/{id}`

***Paramètres :***
+ `id` — l'identifiant de l'application

***Permissions nécessaires :***
  `MANAGE_CLIENTS`

***Réponse :***
  Une application.
<details>
<summary>Exemple de réponse</summary>

```json
{
  "id": 1,
  "apiKey": "DGoLKceBunvoBlJU22uv",
  "name": "Exemple",
  "allowed": 7,
  "granted": 0,
  "isEnabled": true,
  "hasAppAccess": false,
  "sameSignOn": null
}
```
</details>

***

### Ajouter une nouvelle application

***Requête :***
  `POST /clients`

***Corps :***
  Une application, sans les informations en lecture seule.
<details>
<summary>Exemple de requête</summary>

```json
{
  "name": "Exemple",
  "allowed": 7,
  "granted": 0,
  "isEnabled": true,
  "hasAppAccess": false,
  "sameSignOn": null
}
```
</details>

***Permissions nécessaires :***
  `MANAGE_CLIENTS`

***Réponse :***
  L'application nouvellement créée.
<details>
<summary>Exemple de réponse</summary>

```json
{
  "id": 1,
  "apiKey": "DGoLKceBunvoBlJU22uv",
  "name": "Exemple",
  "allowed": 7,
  "granted": 0,
  "isEnabled": true,
  "hasAppAccess": false,
  "sameSignOn": null
}
```
</details>

***

### Modifier une application

***Requête :***
  `PUT /clients/{id}`

***Paramètres :***
+ `id` — l'identifiant de l'application.

***Corps :***
  Une application, sans les informations en lecture seule.
<details>
<summary>Exemple de requête</summary>

```json
{
  "name": "Exemple",
  "allowed": 7,
  "granted": 0,
  "isEnabled": true,
  "hasAppAccess": false,
  "sameSignOn": null
}
```
</details>

***Permissions nécessaires :***
  `MANAGE_CLIENTS`

***Effets de bord :***
  Désactiver une application fermera toutes les sessions ouvertes sur celle-ci.
  
***

### Générer une nouvelle clé d'accès applicatif

***Requête :***
  `POST /clients/{id}/app-access-secret`

***Paramètres :***
+ `id` — l'identifiant de l'application.

***Permissions nécessaires :***
  `MANAGE_CLIENTS`

***Réponse :***
  Un objet avec un champ `secret` contenant la nouvelle clé.
<details>
<summary>Exemple de réponse</summary>

```json
{ "secret": "Up1yvlOL-MJHnaEd4Mvxe-aY9gbMpa" }
```
</details>

  
***

### Générer une nouvelle clé pour le SSO (et modifier l'algorithme JWT)

***Requête :***
  `POST /clients/{id}/sso-secret`

***Paramètres :***
+ `id` — l'identifiant de l'application.

***Corps :***
  Un objet avec un champ `signatureType` qui contient l'algorithme JWT voulu. Le seul algorithme supporté actuellement est `HS256` (HMAC-SHA-256). 
<details>
<summary>Exemple de requête</summary>

```json
{ "signatureType": "HS256" }
```
</details>

***Permissions nécessaires :***
  `MANAGE_CLIENTS`

***Réponse :***
  Un objet avec un champ `secret` contenant la nouvelle clé, et un champ `signatureType` qui rappelle l'algorithme choisi.
<details>
<summary>Exemple de réponse</summary>

```json
{
  "secret": "Up1yvlOL-MJHnaEd4Mvxe-aY9gbMpa",
   "signatureType": "HS256" 
}
```
</details>

  
***

### Supprimer une application

***Requête :***
  `DELETE /clients/{id}`

***Paramètres :***
+ `id` — l'identifiant de l'application.

***Permissions nécessaires :***
  `MANAGE_CLIENTS`
