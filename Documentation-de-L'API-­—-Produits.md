*Toutes les requêtes suivantes nécéssitent d'être connecté.*

## `GET /products`

Récupère tous les produits.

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

## `GET /products/{id}`

Récupère un produit spécifique.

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

## `GET /products/{id}/image`

Récupère l'image d'un produit spécifique.

***Paramètres :***
+ `id` — l'identifiant du produit

***Permissions nécessaires :***
  `SEE_PRODUCTS_AND_CATEGORIES`

***Réponse :***
  L'image du produit au format PNG, aux dimensions de 400×400 pixels.

## `GET /categories`

Récupère toutes les catégories.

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

## `GET /categories/{id}`

Récupère une catégories particulière.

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

## `POST /products`

Ajoute un nouveau produit.

***Permissions nécessaires :***
  `MANAGE_PRODUCTS`

***Corps de la requête :***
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

