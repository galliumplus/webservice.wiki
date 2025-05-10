## Ressources

### Articles vendus

Un *article vendu* est un résumé des informations d'un article qui est actuellement mis en vente.

Format :
```ts
type ItemsSoldList = ItemSoldCategory[]

type ItemSoldCategory = {
	"label": string, // libellé de la catégorie
	"items": ItemSold[], // articles de la catégorie 
}

type ItemSold = {
  "code": string, // code de vente
  "label": string, // désignation 
  "stock": number, // stock actuel (nombre entier positif)
  "primaryPrice": number, // tarif principal en euros
  "secondaryPrice"?: number, // optionnel, tarif secondaire en euros
  "prices": ItemSellingPrice[], // liste des tarifs
}

type ItemSellingPrice = {
  "pricingId": number, // code de tarification
  "price": number, // tarif correspondant en euros
}
```

### Catégorie/Groupe

Les catégories et les groupes servent à regrouper certains articles entre eux.

Format :
```ts
type Category = {
  "id": int,
  "name": string,
}
```

## Requêtes

> [!NOTE]
> Toutes les requêtes suivantes nécessitent d'être [authentifié](Authentification).

### Récupérer tous les articles vendus

> [!WARNING]
> **API instable** : Cette requête sera amenée à évoluer et n'est pas testée.

***Requête :***
  `GET /items-sold`

***Permissions nécessaires :***
  `SeeProductsAndCategories`

***Réponse :***
  Une liste des produits vendus par catégorie.

<details>
<summary>Exemple de réponse</summary>

```js
[
  {
    "label": "Boissons",
    "items": [
      {
        "code": "A0056",
        "label": "Coca-Cola 33cL", 
        "stock": 34,
        "primaryPrice": 0.8, // 0,80€
        "secondaryPrice": 1, // 1,00€
        "prices": [
          { "pricingId": 2, "price": 1 },
          { "pricingId": 3, "price": 0.8 },
        ],
      }
    ]
  }
]
```
</details>

***

### Récupérer toutes les catégories

***Requête :***
  `GET /categories`

***Permissions nécessaires :***
  `SeeProductsAndCategories`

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
  `SeeProductsAndCategories`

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
  `ManageCategories`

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
  `ManageCategories`

***

### Supprimer une catégorie

***Requête :***
  `DELETE /categories/{id}`

***Paramètres :***
+ `id` — l'identifiant de la catégorie.
