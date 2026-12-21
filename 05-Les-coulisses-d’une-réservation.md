**[Les coulisses de Distopia](https://github.com/john7440/Distopia/wiki/Les-coulisses-de-Distopia) · Épisode 05 sur 11 · 20 s**

Que se passe-t-il entre le clic sur « Réserver » et l’apparition du billet ?

![Les coulisses d’une réservation — L’architecture MVC multicouche](https://raw.githubusercontent.com/wiki/john7440/Distopia/media/05.webp)

[Télécharger le MP4 Full HD](https://raw.githubusercontent.com/john7440/Distopia/main/docs/09-Infographies/les-coulisses-dune-reservation.mp4) · [Fichier HTML interactif](https://github.com/john7440/Distopia/raw/refs/heads/main/docs/09-Infographies/les-coulisses-dune-reservation.html)

Pour avancer scène par scène, faites un clic droit sur **Fichier HTML interactif**, choisissez **Enregistrer le lien sous…** et ouvrez le fichier `.html` dans votre navigateur

### L’architecture MVC multicouche

Le contrôleur reçoit la demande et la transmet au service. Dans une même transaction, le service met à jour le nombre de places et enregistre la réservation via les dépôts JPA. Thymeleaf affiche ensuite le résultat

**Dans le code** · [`ReservationController.java`](https://github.com/john7440/Distopia/blob/main/src/main/java/fr/fms/Distopia/web/ReservationController.java) · [Lire la logique métier](https://github.com/john7440/Distopia/blob/main/src/main/java/fr/fms/Distopia/service/ReservationService.java)

---

[← Deux bases, deux missions](https://github.com/john7440/Distopia/wiki/04-Deux-bases-deux-missions) · [Programme](https://github.com/john7440/Distopia/wiki/Les-coulisses-de-Distopia) · [Accès interdit →](https://github.com/john7440/Distopia/wiki/06-Acc%C3%A8s-interdit)
