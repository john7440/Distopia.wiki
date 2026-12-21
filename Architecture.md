**Fil conducteur** · Alice veut réserver une place à 20 h 45. Suivons sa demande depuis la fiche du film jusqu’à la confirmation

[![Les couches MVC traversées par une réservation](https://raw.githubusercontent.com/wiki/john7440/Distopia/media/05.jpg)](https://github.com/john7440/Distopia/wiki/05-Les-coulisses-d%E2%80%99une-r%C3%A9servation)

## Du clic au billet

| Étape | Ce qui se passe |
| --- | --- |
| 1 · Vue | Le formulaire de réservation transmet la séance et la quantité à `POST /reserve` |
| 2 · Contrôleur | [ReservationController](https://github.com/john7440/Distopia/blob/main/src/main/java/fr/fms/Distopia/web/ReservationController.java) identifie le spectateur connecté et appelle le service |
| 3 · Verrou | [SeanceRepository](https://github.com/john7440/Distopia/blob/main/src/main/java/fr/fms/Distopia/dao/SeanceRepository.java) charge la séance avec un verrou en écriture |
| 4 · Transaction | [ReservationService](https://github.com/john7440/Distopia/blob/main/src/main/java/fr/fms/Distopia/service/ReservationService.java) vérifie la disponibilité, décompte les places et crée ou complète la réservation |
| 5 · Confirmation | Le spectateur retrouve sa réservation dans la vue Thymeleaf de `/my-reservations` |

### Pourquoi le dernier fauteuil ne se vend qu’une fois

Le service conserve le verrou pendant toute la transaction. Si Sami demande la même séance, sa lecture avec verrou attend que celle d’Alice se termine. Après la validation d’Alice, Sami lit le nouveau compteur et le service refuse sa demande si la salle est complète

[Voir la scène en 20 secondes](https://github.com/john7440/Distopia/wiki/01-La-derni%C3%A8re-place) · [Ouvrir le diagramme de séquence](https://github.com/john7440/Distopia/blob/main/docs/03-Sequence/Sequence%20-%20Reservation.png)

## Où vont les données ?

- **MariaDB** relie les utilisateurs, les cinémas, les films, les séances et les réservations. [Voir le modèle de données](https://github.com/john7440/Distopia/blob/main/docs/08-Data-Model/MLD.png)
- **MongoDB** conserve les bilans d’import et leurs avertissements. [Découvrir les deux bases](https://github.com/john7440/Distopia/wiki/04-Deux-bases-deux-missions)
- **Caffeine** garde temporairement en mémoire des réponses de TMDB. La disponibilité des places est vérifiée en base au moment de la réservation. [Voir le cache en action](https://github.com/john7440/Distopia/wiki/03-Une-affiche-d%C3%A9j%C3%A0-en-m%C3%A9moire)

## Qui peut agir ?

[Spring Security](https://github.com/john7440/Distopia/blob/main/src/main/java/fr/fms/Distopia/config/SecurityConfig.java) contrôle l’accès aux pages. Le service métier protège ensuite les billets vendus, y compris lorsqu’un administrateur tente de modifier une séance réservée

**À voir** · [Accès interdit](https://github.com/john7440/Distopia/wiki/06-Acc%C3%A8s-interdit) · [Le billet protégé](https://github.com/john7440/Distopia/wiki/08-Le-billet-prot%C3%A9g%C3%A9) · [Diagramme des couches](https://github.com/john7440/Distopia/blob/main/docs/06-Architecture/Layered-Architecture-Diagram.png)
