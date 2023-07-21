## Solution Visual Studio

La solution est décomposée en trois projets : Core, FakeDatabase et Service.
Core contient les classes métier et les interfaces des DAOs. FakeDatabase est
une implémentation des DAOs basée sur des dictionnaires, utile pour les tests
unitaires. Service est le projet ASP.NET et contient les contrôleurs, les DTOs
et le middleware.

## Espaces de noms

Le projet utilise `GalliumPlus.WebApi` comme espace de noms de base.
L'application est alors découpée en cinq espaces de noms: `Core` rassemble le
code métier et les interfaces des DAOs, `Data` contient les implémentations des
DAOs, `Controllers` contient les différents contrôleurs, `Dto` contient les DTOs
et leurs Mappers, et `Middleware` contient le middleware (authentification,
autorisation, gestion d'erreurs, ...).

## Architecture logicielle

Le projet utilise une architecture MVC: `Core` et `Data` forment le *Modèle*,
`Dto` fait office de *Vue*, et `Controllers` est la partie *Contrôleur*.

Il n'y a pas de « vue » à proprement parler, car cette partie est gérée par le framework.

## Diagramme de paquets

```mermaid
flowchart LR
  Data --> Core
  Dto --> Core
  Controller --> Data
  Controller --> Core
  Controller --> Dto
  Controller --> Middleware
  Middleware --> Core
```