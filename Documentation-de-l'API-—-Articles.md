## Ressources

### Articles vendus

Un *article vendu* est un résumé des informations d'un article qui est actuellement mis en vente.

Format :
```ts
type ItemsSoldList = ItemSoldCategory[]

type ItemSoldCategory = {
	"name": string, // nom de la catégorie
	"items": ItemSold[], // articles de la catégorie 
}

type ItemSold = {
  "id": number, // identifiant de l'article
  "name": string, // désignation
  "memberPrice": number, // tarif adhérent en euros
  "nonMemberPrice": number | null, // tarif non-adhérent en euros
      // null => exclusivité adhérents
  "isAvailable": boolean, // indique si l'article peut être vendu
  "availableStock": number | null, // qté restante disponible
      // nombre entier positif, null => pas de stock défini
  "isBundle": boolean, // indique si l'article est une formule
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
