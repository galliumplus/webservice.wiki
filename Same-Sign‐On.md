# Redirection vers la page de connexion

Pour inviter l'utilisateur à se connecter, il doit être redirigé vers une URL composée comme ceci :
```
https://<DOMAINE>/login?service=<VOTRE CLE API>
```
Le domaine à utiliser (au 11/07/2024) est `gallium.etiq-dijon.fr`.

# Récupération des informations de connexion

Lorsqu'un utilisateur se connecte, il est redirigé vers l'URL de connexion de votre site (qui doit être paramétrée dans Gallium) avec un paramètre `token` dans l'URL qui contiendra les informations. Votre site doit donc accepter les requêtes `GET` sur cette URL et capturer le jeton.

Le jeton en question est un [*JWT*](https://jwt.io) qui contiendra les informations suivantes :

```json
{
/*** informations importantes ***/
  "exp": 1516240222, // horodatage d'expiration du jeton
  "galliumplus.sso.userId": "ab123456", // l'identifiant utilisateur
  "galliumplus.sso.immutableUserId": 134, // l'identifiant immmuable

/*** autres informations ***/
  "iat": 1516239022, // horodatage de création du jeton
  "iss": "gallium-1.0.2.2311211511-beta-release@api.gallium.etiq-dijon.fr", // identification du serveur qui a généré le jeton
  "sub": "134", // l'identifiant immuable sous forme de texte respectant la norme JWT
}
```
