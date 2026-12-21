**[Les coulisses de Distopia](https://github.com/john7440/Distopia/wiki/Les-coulisses-de-Distopia) · Épisode 10 sur 11 · 20 s**

Comment vérifier que le site démarre encore après une modification ?

![Silence, ça tourne ! — L’intégration continue et Docker](https://raw.githubusercontent.com/wiki/john7440/Distopia/media/10.webp)

[Télécharger le MP4 Full HD](https://raw.githubusercontent.com/john7440/Distopia/main/docs/09-Infographies/silence-ca-tourne.mp4) · [Fichier HTML interactif](https://github.com/john7440/Distopia/raw/refs/heads/main/docs/09-Infographies/silence-ca-tourne.html)

Pour avancer scène par scène, faites un clic droit sur **Fichier HTML interactif**, choisissez **Enregistrer le lien sous…** et ouvrez le fichier `.html` dans votre navigateur

### L’intégration continue et Docker

GitHub Actions lance quatre tâches en parallèle. La tâche Docker construit l’image et attend que les deux bases soient prêtes. Elle vérifie ensuite la réponse de la page d’accueil avant d’arrêter les conteneurs de test

**Dans le code** · [`ci.yml`](https://github.com/john7440/Distopia/blob/main/.github/workflows/ci.yml) · [Lire la configuration Docker Compose](https://github.com/john7440/Distopia/blob/main/compose.yaml)

---

[← Des milliers de fauteuils](https://github.com/john7440/Distopia/wiki/09-Des-milliers-de-fauteuils) · [Programme](https://github.com/john7440/Distopia/wiki/Les-coulisses-de-Distopia) · [La bande-annonce se fait attendre →](https://github.com/john7440/Distopia/wiki/11-La-bande-annonce-se-fait-attendre)
