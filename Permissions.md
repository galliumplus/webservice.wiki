## Système de permissions

Les permissions sont attribuées pour chaque session en fonction du rôle de
l'utilisateur et de l'application depuis laquelle il se connecte. Les
applications peuvent limiter et/ou augmenter les permissions données par les rôles.

```mermaid
flowchart LR
    A[Utilisateur] --> B[Rôle]
    B --> C([Permissions])
    D[Application] ---> E([Permissions accordées])
    D ---> G([Permissions autorisées])
    C --> F{Ajoute}
    E --> F
    F --> H{Filtre}
    G --> H
    H --> I([Permissions de session])
```

Les bots étant des applications et non des utilisateurs, leurs permissions sont
déterminées uniquement à partir des permissions d'application. 

```mermaid
flowchart LR
    A["Bot (application)"] --> B([Permissions accordées])
    B --> C([Permissions de session])
```

## Liste des permissions

Une permission A héritant d'une autre permission B signifie que si la permission
A est donnée, la permission B l'est aussi implicitement.

+ `SeeProductsAndCategories` :
  Accès en lecture aux produits et catégories.

+ `ManageProducts` :
  Gestion des produits (accès à tous, création, modification et suppression).
  Hérite de `SeeProductsAndCategories`.

+ `ManageCategories` :
  Gestion des catégories (accès, création, modification et suppression).
  Hérite de `SeeProductsAndCategories`.

+ `SeeAllUsersAndRoles` :
  Accès en lecture à tous les comptes et rôles.

+ `ManageDeposits`
  Gestion des acomptes (ajout et retrait).
  Hérite de `SeeAllUsersAndRoles`.

+ `ManageUsers` :
  Gestion des utilisateurs (création, modification et suppression de compte).
  Hérite de `ManageDeposits`.

+ `ManageRoles` :
  Gestion des rôles (création, modification et suppression).
  Hérite de `SeeAllUsersAndRoles`

+ `ReadLogs` :
  Accès aux logs.

+ `ResetMemberships` :
  Permission de révoquer toutes les adhésions.
  Hérite de `ManageUsers`
  
+ `ManageClients` :
  Gestion des applications (visualisation, création, modification et suppression).

+ `UseDeveloperTools` :
  Permets d'utiliser les différents outils de développement associés à Gallium.
  
+ `ManagePrices` :
  Gestion des tarifs article (accès à tous, création, modification et suppression).
  Hérite de `SeeProductsAndCategories`.