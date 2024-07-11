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

## Requêtes

| *NOTE : Toutes les requêtes suivantes nécessitent d'être authentifié.* |
| ---------------------------------------------------------------------- |

### Récupérer tous les articles vendus

**⚠️ API instable :** cette API n'est pas testée.

***Requête :***
  `GET /items-sold`

***Permissions nécessaires :***
  `SEE_PRODUCTS_AND_CATEGORIES`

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
