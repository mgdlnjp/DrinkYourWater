# Publier DrinkYourWater avec fastlane

Les builds sont faits par EAS (`eas build`). fastlane envoie les builds et les fiches des stores.
Aucune commande ici ne publie l'app ni ne l'envoie en validation : c'est toujours toi qui cliques sur « Publier ».

## À faire une fois (toi)

**Google Play**
1. Créer le compte développeur Google Play (25 $, une seule fois).
2. Créer l'app dans la Play Console, puis y envoyer le tout premier build à la main (Google l'exige pour une nouvelle app).
3. Créer une clé de compte de service (Play Console > Configuration > Accès à l'API) et enregistrer le fichier JSON ici :
   `fastlane/keys/play-store-key.json`

**App Store**
1. Compte Apple Developer (99 $ par an).
2. Créer l'app dans App Store Connect.
3. Créer une clé d'API (App Store Connect > Utilisateurs et accès > Intégrations), puis l'enregistrer ici :
   `fastlane/keys/app-store-connect.json`, au format
   `{ "key_id": "…", "issuer_id": "…", "key": "-----BEGIN PRIVATE KEY-----\n…" }`

Le dossier `keys/` n'est jamais envoyé sur GitHub.

## Commandes

| Commande | Ce qu'elle fait |
|---|---|
| `fastlane android check` | Vérifie que la clé Google fonctionne |
| `fastlane android metadata dry:true` | Vérifie la fiche Google Play sans rien changer |
| `fastlane android metadata` | Envoie titres, descriptions et images dans les 7 langues |
| `fastlane android internal aab:chemin/app.aab` | Envoie un build en test interne, en brouillon |
| `fastlane ios metadata` | Envoie la fiche App Store (sans envoi en validation) |

## Les textes

Dans `metadata/` : un dossier par langue, un fichier par champ.
- Google Play : `metadata/android/<langue>/`, avec title (30 car.), short_description (80) et full_description (4000).
- App Store : `metadata/<langue>/`, avec name, subtitle (30), keywords (100) et description.

Pour changer un texte, modifie le fichier puis relance la commande « metadata ».
