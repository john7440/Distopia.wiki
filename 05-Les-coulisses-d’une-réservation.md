**[Les coulisses de Distopia](https://github.com/john7440/Distopia/wiki/Les-coulisses-de-Distopia) · Épisode 05 sur 11 · 20 s**

Que se passe-t-il entre le clic sur « Réserver » et l’apparition du billet ?

[![Les coulisses d’une réservation — L’architecture MVC multicouche](https://raw.githubusercontent.com/wiki/john7440/Distopia/media/05.webp)](https://john7440.github.io/Distopia/les-coulisses-dune-reservation.html)

[**▶ Ouvrir le lecteur interactif**](https://john7440.github.io/Distopia/les-coulisses-dune-reservation.html) · [Télécharger le MP4 Full HD](https://raw.githubusercontent.com/john7440/Distopia/main/docs/09-Infographies/les-coulisses-dune-reservation.mp4)

Cliquez sur l’animation pour ouvrir le lecteur. Utilisez les flèches pour passer d’une scène à l’autre

### L’architecture MVC multicouche

Le contrôleur reçoit la demande et la transmet au service. Dans une même transaction, le service met à jour le nombre de places et enregistre la réservation via les dépôts JPA. Thymeleaf affiche ensuite le résultat

**Dans le code** · [`ReservationController.java`](https://github.com/john7440/Distopia/blob/main/src/main/java/fr/fms/Distopia/web/ReservationController.java) · [Lire la logique métier](https://github.com/john7440/Distopia/blob/main/src/main/java/fr/fms/Distopia/service/ReservationService.java)

---

[← Deux bases, deux missions](https://github.com/john7440/Distopia/wiki/04-Deux-bases-deux-missions) · [Programme](https://github.com/john7440/Distopia/wiki/Les-coulisses-de-Distopia) · [Accès interdit →](https://github.com/john7440/Distopia/wiki/06-Acc%C3%A8s-interdit)
