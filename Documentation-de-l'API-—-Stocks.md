## Ressources

### Produit

| *ATTENTION :  Toute l'API des produits est dépréciée en faveur des nouvelles API d'articles et de tarification. Elle existe seulement pour la compatibilité avec l'application de bureau Gallium V2.* |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |

Un produit est un des différents produits vendus par l'ETIQ (boissons, snacks,
produits dérivés...).

Format simple :
```ts
type Product = {
  "id": int,
  "name": string,
  "stock": int,
  "nonMemberPrice": decimal,
  "memberPrice": decimal,
  "availability": "AUTO" | "NEVER" | "ALWAYS",
  "category": int,  
}
```

Format détaillé :
```ts
type ProductDetails = {
  "id": int,
  "name": string,
  "stock": int,
  "nonMemberPrice": decimal,
  "memberPrice": decimal,
  "availability": "AUTO" | "NEVER" | "ALWAYS",
  "available": boolean,
  "category": Category,
}
```

### Catégorie

Une catégorie va regrouper certains produits entre eux. Un produit ne peut pas
appartenir à plusieurs catégories en même temps.

Format :
```ts
type Category = {
  "id": int,
  "name": string,
}
```

## Requêtes

| *NOTE : Toutes les requêtes suivantes nécessitent d'être authentifié.* |
| ---------------------------------------------------------------------- |

### Récupérer tous les produits *(déprécié)*

***Requête :***
  `GET /products`

***Permissions nécessaires :***
  `SEE_PRODUCTS_AND_CATEGORIES`

***Réponse :***
  Une liste de produits.
<details>
<summary>Exemple de réponse</summary>

```json
[
  {
    "id": 1,
    "name": "KitKat",
    "stock": 14,
    "nonMemberPrice": 0.8,
    "memberPrice": 0.6,
    "availability": "AUTO",
    "category": 1
  }
]
```
</details>

***

### Récupérer un produit spécifique *(déprécié)*

***Requête :***
  `GET /products/{id}`

***Paramètres :***
+ `id` — l'identifiant du produit

***Permissions nécessaires :***
  `SEE_PRODUCTS_AND_CATEGORIES`

***Réponse :***
  Un produit détaillé.
<details>
<summary>Exemple de réponse</summary>

```json
{
  "id": 1,
  "name": "KitKat",
  "stock": 14,
  "nonMemberPrice": 0.8,
  "memberPrice": 0.6,
  "availability": "AUTO",
  "available": true,
  "category": {
    "id": 1,
    "name": "Snacks"
  }
}
```
</details>

***

### Récupérer l'image d'un produit *(déprécié)*

***Requête :***
  `GET /products/{id}/image`

***Paramètres :***
+ `id` — l'identifiant du produit

***Permissions nécessaires :***
  `SEE_PRODUCTS_AND_CATEGORIES`

***Réponse :***
  L'image du produit au format PNG, aux dimensions de 400×400 pixels.

***

### Ajouter un nouveau produit *(déprécié)*

***Requête :***
  `POST /products`

***Corps :***
  Un produit.
<details>
<summary>Exemple de requête</summary>

```json
{
  "name": "Coca-Cola",
  "stock": 40,
  "nonMemberPrice": 1,
  "memberPrice": 0.8,
  "availability": "AUTO",
  "category": 0
}
```
</details>

***Permissions nécessaires :***
  `MANAGE_PRODUCTS`

***Réponse :***
  Le produit nouvellement créé.
<details>
<summary>Exemple de réponse</summary>

```json
{
  "id": 2,
  "name": "Coca-Cola",
  "stock": 40,
  "nonMemberPrice": 1,
  "memberPrice": 0.8,
  "availability": "AUTO",
  "category": 0
}
```
</details>

***

### Modifier un produit *(déprécié)*

***Requête :***
  `PUT /products/{id}`

***Paramètres :***
+ `id` — l'identifiant du produit.

***Corps :***
  Un produit.
<details>
<summary>Exemple de requête</summary>

```json
{
  "name": "Coca-Cola",
  "stock": 20,
  "nonMemberPrice": 1,
  "memberPrice": 0.8,
  "availability": "AUTO",
  "category": 0
}
```
</details>

***Permissions nécessaires :***
  `MANAGE_PRODUCTS`

***

### Ajouter/modifier l'image d'un produit *(déprécié)*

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

### Supprimer un produit *(déprécié)*

***Requête :***
  `DELETE /products/{id}`

***Paramètres :***
+ `id` — l'identifiant du produit.

***Permissions nécessaires :***
  `MANAGE_PRODUCTS`

***

### Retirer l'image d'un produit *(déprécié)*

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
