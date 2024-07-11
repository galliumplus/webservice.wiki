## Ressources

### Utilisateur

Un utilisateur est un adhérent, un ancien adhérent ou quelqu'un d'autre qui utilise une application Gallium+.

Format simple :
```ts
type User = {
  "id": string, // attention, l'identifiant est une chaîne
  "firstName": string,
  "lastName": string,
  "email": string,
  "role": int,
  "year": int,
  "deposit": decimal | null,
  "isMember": bool
}
```

Format détaillé :
```ts
type User = {
  "id": string,
  "firstName": string,
  "lastName": string,
  "email": string,
  "role": Role, // seule différence: le rôle est un objet complet
  "year": int,
  "deposit": decimal | null,
  "isMember": bool
}
```

### Rôle

Un « rôle » décris le rôle d'un ou de plusieurs utilisateurs au sein de l'association. Il sert notamment à déterminer les permissions de ces utilisateurs (voir [Système de permissions](Permissions#Système-de-permissions)).

Format :
```ts
type Role = {
  "id": int,
  "name": string,
  "permissions": uint,
}
```

## Requêtes


### Récupérer tous les utilisateurs

***Requête :***
  `GET /users`

***Nécessite d'être authentifié avec les permissions suivantes :***
  `SEE_ALL_USERS_AND_ROLES`

***Réponse :***
  Une liste d'utilisateurs.
<details>
<summary>Exemple de réponse</summary>

```json
[
  {
	"id": "mf187870",
	"firstName": "Matéo",
	"lastName": "Favard",
	"email": "mateo.favard@iut-dijon.u-bourgogne.fr",
	"role": 1,
	"year": "3A",
	"deposit": 3.40,
	"isMember": true
  }
]
```
</details>

***

### Récupérer un utilisateur spécifique

***Requête :***
  `GET /users/{id}`

***Paramètres :***
+ `id` — l'identifiant de l'utilisateur

***Nécessite d'être authentifié avec les permissions suivantes :***
  `SEE_ALL_USERS_AND_ROLES`, sauf si l'identifiant correspond à l'utilisateur connecté

***Réponse :***
  Un utilisateur détaillé.
<details>
<summary>Exemple de réponse</summary>

```json
{
  "id": "mf187870",
  "firstName": "Matéo",
  "lastName": "Favard",
  "email": "mateo.favard@iut-dijon.u-bourgogne.fr",
  "role": {
    "id": 1,
    "name": "Adhérent",
    "permissions": 0
  },
  "year": "3A",
  "deposit": 3.40,
  "isMember": true
}
```
</details>

***

### Récupérer l'utilisateur connecté

***Requête :***
  `GET /users/@me`

***Nécessite d'être authentifié***

***Réponse :***
  Un utilisateur détaillé.:
<details>
<summary>Exemple de réponse</summary>

```json
{
  "id": "mf187870",
  "firstName": "Matéo",
  "lastName": "Favard",
  "email": "mateo.favard@iut-dijon.u-bourgogne.fr",
  "role": {
    "id": 1,
    "name": "Adhérent",
    "permissions": 0
  },
  "year": "3A",
  "deposit": 3.40,
  "isMember": true
}
```
</details>

***

### Ajouter un nouvel utilisateur

***Requête :***
  `POST /users`

***Corps :***
  Un utilisateur.
<details>
<summary>Exemple de requête</summary>

```json
{
  "id": "ar113926",
  "firstName": "Aimeric",
  "lastName": "ROURA",
  "email": "aimericr@mail.fr",
  "role": 1,
  "year": "3A",
  "deposit": null,
  "isMember": false,
}
```
</details>

***Nécessite d'être authentifié avec les permissions suivantes :***
  `MANAGE_USERS`

***Réponse :***
  L'utilisateur nouvellement créé.
<details>
<summary>Exemple de réponse</summary>

```json
{
  "id": "ar113926",
  "firstName": "Aimeric",
  "lastName": "ROURA",
  "email": "aimericr@mail.fr",
  "role": 1,
  "year": "3A",
  "deposit": null,
  "isMember": false,
}
```
</details>

***Effets de bord :***
  Si l'adresse mail est valide, l'utilisateur recevra un message pour qu'il active son compte.

***

### Modifier un utilisateur

***Requête :***
  `PUT /users/{id}`

***Paramètres :***
+ `id` — l'identifiant de l'utilisateur.

***Corps :***
  Un utilisateur.
<details>
<summary>Exemple de requête</summary>

```json
{
  "id": "ar113926",
  "firstName": "Aimeric",
  "lastName": "ROURA",
  "email": "aimericr@mail.fr",
  "role": 1,
  "year": "3A",
  "deposit": null,
  "isMember": false,
}
```
</details>

***Permissions nécessaires :***
  `MANAGE_USERS`

***

### Ajouter/modifier l'image d'un produit

***Requête :***
  `PUT /products/{id}/image`

***Paramètres :***
+ `id` — l'identifiant du produit.

***Corps :***
  Une image, au format PNG, JPEG, WEBP ou BMP. Elle sera automatiquement
  convertie au format PNG et redimensionnée en 400×400 pixels.

***Permissions nécessaires :***
  `MANAGE_PRODUCTS`

***

### Supprimer un produit

***Requête :***
  `DELETE /products/{id}`

***Paramètres :***
+ `id` — l'identifiant du produit.

***Permissions nécessaires :***
  `MANAGE_PRODUCTS`

***

### Retirer l'image d'un produit

***Requête :***
  `DELETE /products/{id}/image`

***Paramètres :***
+ `id` — l'identifiant du produit.

***Permissions nécessaires :***
  `MANAGE_PRODUCTS`

***

### Récupérer toutes les catégories

***Requête :***
  `GET /categories`

***Permissions nécessaires :***
  `SEE_PRODUCTS_AND_CATEGORIES`

***Réponse :***
  Une liste de catégories.
<details>
<summary>Exemple de réponse</summary>

```json
[
  {
    "id": 1,
    "name": "Snacks"
  }
]
```
</details>

***

### Récupérer une catégorie spécifique

***Requête :***
  `GET /categories/{id}`

***Paramètres :***
+ `id` — l'identifiant de la catégorie.

***Permissions nécessaires :***
  `SEE_PRODUCTS_AND_CATEGORIES`

***Réponse :***
  Une catégorie.
<details>
<summary>Exemple de réponse</summary>

```json
{
  "id": 1,
  "name": "Snacks"
}
```
</details>

***

### Ajouter une nouvelle catégorie

***Requête :***
  `POST /categories`

***Corps :***
  Une catégorie.
<details>
<summary>Exemple de requête</summary>

```json
{
  "name": "Boissons",
}
```
</details>

***Permissions nécessaires :***
  `MANAGE_CATEGORIES`

***Réponse :***
  La catégorie nouvellement créée.
<details>
<summary>Exemple de réponse</summary>

```json
{
  "id": 2,
  "name": "Boissons",
}
```
</details>

***

### Modifier une catégorie

***Requête :***
  `PUT /categories/{id}`

***Paramètres :***
+ `id` — l'identifiant de la catégorie.

***Corps :***
  Une catégorie.
<details>
<summary>Exemple de requête</summary>

```json
{
  "name": "Boissons",
}
```
</details>

***Permissions nécessaires :***
  `MANAGE_CATEGORIES`

***

### Supprimer une catégorie

***Requête :***
  `DELETE /categories/{id}`

***Paramètres :***
+ `id` — l'identifiant de la catégorie.