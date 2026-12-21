**[Les coulisses de Distopia](https://github.com/john7440/Distopia/wiki/Les-coulisses-de-Distopia) · Épisode 03 sur 11 · 20 s**

Alice et Sami consultent les mêmes films à quelques minutes d’intervalle. Combien d’appels faut-il à TMDB ?

![Une affiche déjà en mémoire — Le cache Caffeine](https://raw.githubusercontent.com/wiki/john7440/Distopia/media/03.webp)

[Télécharger le MP4 Full HD](https://raw.githubusercontent.com/john7440/Distopia/main/docs/09-Infographies/une-affiche-deja-en-memoire.mp4) · [Fichier HTML interactif](https://github.com/john7440/Distopia/raw/refs/heads/main/docs/09-Infographies/une-affiche-deja-en-memoire.html)

Pour avancer scène par scène, faites un clic droit sur **Fichier HTML interactif**, choisissez **Enregistrer le lien sous…** et ouvrez le fichier `.html` dans votre navigateur

### Le cache Caffeine

À la première consultation, Distopia récupère la liste et la garde en mémoire. Tant que cette entrée reste dans le cache, les visiteurs suivants la réutilisent. Elle expire six heures après son écriture

**Dans le code** · [`CacheConfig.java`](https://github.com/john7440/Distopia/blob/main/src/main/java/fr/fms/Distopia/config/CacheConfig.java) · [Suivre la requête de la page d’accueil](https://github.com/john7440/Distopia/blob/main/src/main/java/fr/fms/Distopia/web/IndexController.java)

---

[← De l’affiche à la séance](https://github.com/john7440/Distopia/wiki/02-De-l%E2%80%99affiche-%C3%A0-la-s%C3%A9ance) · [Programme](https://github.com/john7440/Distopia/wiki/Les-coulisses-de-Distopia) · [Deux bases, deux missions →](https://github.com/john7440/Distopia/wiki/04-Deux-bases-deux-missions)
