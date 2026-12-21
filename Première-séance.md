**Objectif** · Lancer Distopia avec Docker, remplir le programme et réserver une première place

## 1 · Préparer la salle

Avec Git et Docker Compose installés, ouvrez un terminal PowerShell

```powershell
git clone https://github.com/john7440/Distopia.git
Set-Location Distopia
Copy-Item .env.example .env
```

Dans le fichier local `.env`, renseignez les valeurs utiles à votre parcours. Gardez ce fichier hors du dépôt

| Pour… | Variables |
| --- | --- |
| Démarrer MariaDB et MongoDB | `DISTOPIA_DB_PASSWORD`, `DISTOPIA_DB_ROOT_PASSWORD`, `DISTOPIA_MONGO_PASSWORD` |
| Créer le compte administrateur au premier démarrage | `ADMIN_USERNAME`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` |
| Importer les films depuis TMDB | `TMDB_API_TOKEN` avec le jeton de lecture de l’API |

## 2 · Ouvrir les portes

```powershell
docker compose up -d --build
docker compose ps
```

Attendez le démarrage des deux bases puis de l’application. Ouvrez [Distopia en local](http://localhost:8080/index). Si la page tarde à répondre, consultez les journaux avec `docker compose logs -f app`

## 3 · Remplir le programme

1. Connectez-vous avec le compte administrateur
2. Dans [Cinémas](http://localhost:8080/admin/cinemas), choisissez **Importer CSV** pour charger les salles du [fichier fourni](https://github.com/john7440/Distopia/blob/main/src/main/resources/data/cinemas.csv)
3. Avec le jeton TMDB, ouvrez [l’import de films](http://localhost:8080/admin/import-movies) pour récupérer les films à l’affiche et générer des séances fictives
4. Sans jeton, ajoutez manuellement un film puis une séance future dans un cinéma actif

## 4 · Réserver un fauteuil

Déconnectez-vous du compte administrateur et créez un compte spectateur. Ouvrez la fiche d’un film, choisissez le cinéma, le jour et l’horaire puis validez le nombre de places. Retrouvez le billet dans [Mes réservations](http://localhost:8080/my-reservations)

Pour arrêter les conteneurs en conservant les données, exécutez `docker compose down`

**À voir** · [Des milliers de fauteuils](https://github.com/john7440/Distopia/wiki/09-Des-milliers-de-fauteuils) · [De l’affiche à la séance](https://github.com/john7440/Distopia/wiki/02-De-l%E2%80%99affiche-%C3%A0-la-s%C3%A9ance) · [Guide d’installation complet](https://github.com/john7440/Distopia#installation)
