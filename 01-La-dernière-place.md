**[Les coulisses de Distopia](https://github.com/john7440/Distopia/wiki/Les-coulisses-de-Distopia) · Épisode 01 sur 11 · 20 s**

Deux personnes cliquent au même instant. Qui obtient le dernier fauteuil ?

![La dernière place — Le verrou pessimiste](https://raw.githubusercontent.com/wiki/john7440/Distopia/media/01.webp)

[Télécharger le MP4 Full HD](https://raw.githubusercontent.com/john7440/Distopia/main/docs/09-Infographies/verrou-pessimiste.mp4) · [Fichier HTML interactif](https://github.com/john7440/Distopia/raw/refs/heads/main/docs/09-Infographies/verrou-pessimiste.html)

Pour avancer scène par scène, faites un clic droit sur **Fichier HTML interactif**, choisissez **Enregistrer le lien sous…** et ouvrez le fichier `.html` dans votre navigateur

### Le verrou pessimiste

MariaDB verrouille la ligne de la séance pendant la réservation d’Alice. Sami attend la fin de la transaction puis relit le nombre de places disponibles. Le compteur est à zéro, sa demande est refusée

**Dans le code** · [`SeanceRepository.java`](https://github.com/john7440/Distopia/blob/main/src/main/java/fr/fms/Distopia/dao/SeanceRepository.java) · [Tester deux réservations concurrentes](https://github.com/john7440/Distopia/blob/main/src/test/java/fr/fms/Distopia/integration/mariadb/MariaDbReservationConcurrencyIntegrationTest.java)

---

[← Accueil](https://github.com/john7440/Distopia/wiki/Home) · [Programme](https://github.com/john7440/Distopia/wiki/Les-coulisses-de-Distopia) · [De l’affiche à la séance →](https://github.com/john7440/Distopia/wiki/02-De-l%E2%80%99affiche-%C3%A0-la-s%C3%A9ance)
