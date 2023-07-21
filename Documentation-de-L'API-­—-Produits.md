*Toutes les requêtes suivantes nécéssitent d'être connecté.*

## Récupérer tous les produits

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


## Récupérer un produit spécifique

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


## Récupérer l'image d'un produit

***Requête :***
  `GET /products/{id}/image`

***Paramètres :***
+ `id` — l'identifiant du produit

***Permissions nécessaires :***
  `SEE_PRODUCTS_AND_CATEGORIES`

***Réponse :***
  L'image du produit au format PNG, aux dimensions de 400×400 pixels.


## Ajouter un nouveau produit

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

## Modifier un produit

***Requête***

## Récupérer toutes les catégories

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

## Récupérer une catégorie particulière.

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

## `POST /categories`

Ajoute une nouvelle catégorie.

***Permissions nécessaires :***
  `MANAGE_CATEGORIES`

***Corps de la requête :***
  Une catégorie.
<details>
<summary>Exemple de requête</summary>

```json
{
  "name": "Boissons",
}
```
</details>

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

