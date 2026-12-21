**[Les coulisses de Distopia](https://github.com/john7440/Distopia/wiki/Les-coulisses-de-Distopia) · Épisode 04 sur 11 · 20 s**

Que devient une réservation si le journal des imports est indisponible ?

![Deux bases, deux missions — MariaDB et MongoDB](https://raw.githubusercontent.com/wiki/john7440/Distopia/media/04.webp)

[Télécharger le MP4 Full HD](https://raw.githubusercontent.com/john7440/Distopia/main/docs/09-Infographies/deux-bases-deux-missions.mp4) · [Fichier HTML interactif](https://github.com/john7440/Distopia/raw/refs/heads/main/docs/09-Infographies/deux-bases-deux-missions.html)

Pour avancer scène par scène, faites un clic droit sur **Fichier HTML interactif**, choisissez **Enregistrer le lien sous…** et ouvrez le fichier `.html` dans votre navigateur

### MariaDB et MongoDB

MariaDB relie les films, les cinémas, les séances et les réservations. MongoDB conserve le bilan des imports. Si le journal est indisponible, la billetterie peut continuer à enregistrer les réservations dans MariaDB

**Dans le code** · [`ImportLogService.java`](https://github.com/john7440/Distopia/blob/main/src/main/java/fr/fms/Distopia/service/ImportLogService.java) · [Voir le test du journal des imports](https://github.com/john7440/Distopia/blob/main/src/test/java/fr/fms/Distopia/integration/mongo/MongoImportLogIntegrationTest.java)

---

[← Une affiche déjà en mémoire](https://github.com/john7440/Distopia/wiki/03-Une-affiche-d%C3%A9j%C3%A0-en-m%C3%A9moire) · [Programme](https://github.com/john7440/Distopia/wiki/Les-coulisses-de-Distopia) · [Les coulisses d’une réservation →](https://github.com/john7440/Distopia/wiki/05-Les-coulisses-d%E2%80%99une-r%C3%A9servation)
