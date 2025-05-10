## Ressources

### Tarif

Un tarif est un groupe de prix, comme le tarif adhérent ou le tarif non-adhérent par exemple.

Format :
```ts
type Category = {
    "id": number,
    "shortName": string, // max. 16 caractères
    "longName": string, // max. 50 caractères
    "requiresMembership": boolean,
}
```

## Requêtes

> [!NOTE]
> Toutes les requêtes suivantes nécessitent d'être [authentifié](Authentification).

### Récupérer tous les tarifs actifs

***Requête :***
  `GET /price-lists`

***Permissions nécessaires :***
  `ManagePrices`

***Réponse :***
  Une liste de tarifs.
<details>
<summary>Exemple de réponse</summary>

```json
[
  {
    "id": 1,
    "shortName": "Adhérent",
    "longName": "Tarif normal adhérent",
    "requiresMembership": true
  },
  {
    "id": 2,
    "shortName": "Non-adhérent",
    "longName": "Tarif normal non-adhérent",
    "requiresMembership": false
  }
]
```
</details>

***

### Récupérer un tarif spécifique

***Requête :***
  `GET /price-lists/{id}`

***Paramètres :***
+ `id` — l'identifiant du tarif

***Permissions nécessaires :***
  `ManagePrices`

***Réponse :***
  Un tarif.
<details>
<summary>Exemple de réponse</summary>

```json
{
  "id": 1,
  "shortName": "Adhérent",
  "longName": "Tarif normal adhérent",
  "requiresMembership": true
}
```
</details>

***

### Modifier un tarif

***Requête :***
  `PUT /price-list/{id}`

***Paramètres :***
+ `id` — l'identifiant du tarif.

***Corps :***
  Un tarif (le champ `"id"` est optionnel).
<details>
<summary>Exemple de requête</summary>

```json
{
  "shortName": "Adhérent",
  "longName": "Tarif normal adhérent",
  "requiresMembership": true
}
```
</details>

***Permissions nécessaires :***
  `ManagePrices`

***Réponse :***
  Le tarif modifié.
<details>
<summary>Exemple de réponse</summary>

```json
{
  "id": 1,
  "shortName": "Adhérent",
  "longName": "Tarif normal adhérent",
  "requiresMembership": true
}
```
</details>
