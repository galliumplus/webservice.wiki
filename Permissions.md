## Système de permissions

Les permissions sont attribuées pour chaque session en fonction du rôle de
l'utilisateur et de l'application depuis laquelle il se connecte. Les
applications vont « filtrer » les permissions données par les rôles.

```mermaid
flowchart LR
    A[Utilisateur] --> B[Rôle]
    B --> C[Permissions]
    D[Application] ---> E[Permissions accordées]
    D ---> G[Permissions refusées]
    C --> F{Ajoute}
    E --> F
    F --> H{Retire}
    G --> H
    H --> I[Permissions de session]
```

Les bots étant des applications et non des utlisateurs, leurs permissions sont
déterminées uniquement à partir des permissions d'application. 

```mermaid
flowchart LR
    A["Bot (application)"] --> B[Permissions accordées]
    B --> C[Permissions de session]
```

## Liste des permissions

Une permission A héritant d'une autre permission B signifie que si la permission
A est donnée, la permission B l'est aussi implicitement.

Une permission composée est donnée quand toutes les permissions dont elle est
composée sont données.

+ `SEE_PRODUCTS_AND_CATEGORIES` :
  Accès en lecture aux produits et catégories.

+ `MANAGE_PRODUCTS` :
  Gestion des produits (accès à tous, création, modification et suppression).
  Hérite de `SEE_PRODUCTS_AND_CATEGORIES`.

+ `MANAGE_CATEGORIES` :
  Gestion des catégories (accès, création, modification et suppression).
  Hérite de `SEE_PRODUCTS_AND_CATEGORIES`.

+ `SEE_ALL_USERS_AND_ROLES` :
  Accès en lecture à tous les comptes et rôles.

+ `MANAGE_DEPOSITS`
  Gestion des acomptes (ajout et retrait).
  Hérite de `SEE_ALL_USERS_AND_ROLES`.

+ `MANAGE_USERS` :
  Gestion des utilisateurs (création, modification et suppression de compte).
  Hérite de `MANAGE_DEPOSITS`.

+ `MANAGE_ROLES` :
  Gestion des rôles (création, modification et suppression).
  Hérite de `SEE_ALL_USERS_AND_ROLES`

+ `READ_LOGS` :
  Accès aux logs.

+ `RESET_MEMBERSHIPS` :
  Permission de révoquer toutes les adhésions.
  Hérite de `MANAGE_USERS`

+ `SELL` :
  Faire des ventes.
  Composée de `MANAGE_PRODUCTS` et `MANAGE_DEPOSITS`.
  
+ `MANAGE_CLIENTS` :
  Gestion des applications (visualisation, création, modification et suppression).