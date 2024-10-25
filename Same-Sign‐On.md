# Redirection vers la page de connexion

Pour inviter l'utilisateur à se connecter, il doit être redirigé vers une URL composée comme ceci :
```
https://<DOMAINE>/login?service=<VOTRE CLE API>
```
Le domaine à utiliser (au 11/07/2024) est `gallium.etiq-dijon.fr`.

# Récupération des informations de connexion

Lorsqu'un utilisateur se connecte, il est redirigé vers l'URL de connexion de votre site (qui doit être paramétrée dans Gallium) avec un paramètre `token` dans l'URL qui contiendra les informations. Votre site doit donc accepter les requêtes `GET` sur cette URL et capturer le jeton.

Le jeton en question est un [*JWT*](https://jwt.io/introduction) qui contiendra les informations suivantes :

```js
{
/*** informations importantes ***/
  "exp": 1516240222, // horodatage d'expiration du jeton
  "g-user": "ab123456", // l'identifiant utilisateur
  "g-iuid": 134, // l'identifiant immmuable

/*** informations fournies avec la portée Identité ***/
  "g-fname": "Bob", // prénom de l'utilisateur
  "g-lname": "Bolman", // nom de famille

/*** informations fournies avec la portée E-mail ***/
  "g-email": "bob.bolman@mail.fr", // adresse mail de l'utilisateur

/*** informations fournies avec la portée Rôle ***/
  "g-role": 1, // code du rôle de l'utilisateur
  "g-perms": 0, // permissions de l'utilisateur

/*** informations fournies avec la portée Gallium ***/
  "g-token": "ah7JK3Sr401cVBn3RgQF", // jeton d'accès à l'API Gallium

/*** autres informations ***/
  "iat": 1516239022, // horodatage de création du jeton
  "iss": "gallium-1.0.2.2311211511-beta-release@api.gallium.etiq-dijon.fr", // identification du serveur qui a généré le jeton
  "sub": "134", // l'identifiant immuable sous forme de texte respectant la norme JWT
}
```

Votre serveur doit alors vérifier ce jeton avec son code secret généré depuis Gallium.

# Utilisation de l'API Gallium+

En plus d'authentifier ses utilisateurs, une Application SSO peut utiliser l'API Gallium+ de la même manière qu'un bot (voir [Authentification](Authentification#Pour-les-bots)). Il est recommandé de partager la session, étant donné que l'ouverture peut être lente.