## Solution Visual Studio

La solution est découpée en cinq projets :
+ *Core* qui contient les classes métier et les interfaces des DAOs.
+ *CoreTest* qui contient les tests unitaires.
+ *External* qui rassemble les connections avec des services extérieurs qui ne sont pas utilisés en mode test. Il inclut actuellement la connexion à la base de données et l'envoi de mail. 
+ *Fake* qui contient des « fausses implémentations » pour remplacer les fonctionnalités du projet *External* en mode test.
+ et *WebService*, le projet ASP.NET qui contient les contrôleurs, les DTOs et le middleware.

## Espaces de noms

Le projet utilise `GalliumPlus` comme espace de noms de base.

- `GalliumPlus.Core` - code métier et abstractions
    - `GalliumPlus.Core.Applications` - applications connectées à Gallium
    - `GalliumPlus.Core.Checkout` - caisse
    - `GalliumPlus.Core.Data` - abstractions de stockage des données
    - `GalliumPlus.Core.Email` - abstractions et utilitaires pour l'envoi de mail
    - `GalliumPlus.Core.Exceptions` - exceptions spécifiques à Gallium
    - `GalliumPlus.Core.Logs` - journal d'audit
    - `GalliumPlus.Core.Orders` - prise des commandes
    - `GalliumPlus.Core.Random` - générateurs aléatoires
    - `GalliumPlus.Core.Security` - données sensibles et permissions
    - `GalliumPlus.Core.Stocks` - articles, catégories, tarifs
    - `GalliumPlus.Core.Users` - utilisateurs et rôles
- `GalliumPlus.Data` - implémentations pour `GalliumPlus.Core.Data`
    - `GalliumPlus.Data.Fake`
    - `GalliumPlus.Data.MariaDb`
- `GalliumPlus.Email` - implémentations pour `GalliumPlus.Core.Email`
    - `GalliumPlus.Email.Fake`
    - `GalliumPlus.Email.MailKit`
- `GalliumPlus.WebService`
    - `GalliumPlus.WebService.Controllers` - contrôleurs
    - `GalliumPlus.WebService.Dto` - DTOs
    - `GalliumPlus.WebService.Middleware` - authentification, gestion d'erreur, ... 
    - `GalliumPlus.WebService.Scheduling` - planification et tâches en arrière-plan
    - `GalliumPlus.WebService.Services` - services ou « managers »

## Architecture logicielle

Le projet utilise une architecture MVC: `Core` et `Data` forment le *Modèle*,
`Dto` fait office de *Vue*, et `Controllers` est la partie *Contrôleur*.

Il n'y a pas de « vue » à proprement parler, car cette partie est gérée par le framework.
