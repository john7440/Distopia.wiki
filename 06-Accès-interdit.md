**[Les coulisses de Distopia](https://github.com/john7440/Distopia/wiki/Les-coulisses-de-Distopia) · Épisode 06 sur 11 · 20 s**

Alice est connectée. Pourquoi ne peut-elle pas modifier le programme ?

![Accès interdit — L’authentification et les autorisations](https://raw.githubusercontent.com/wiki/john7440/Distopia/media/06.webp)

[Télécharger le MP4 Full HD](https://raw.githubusercontent.com/john7440/Distopia/main/docs/09-Infographies/acces-interdit.mp4) · [Fichier HTML interactif](https://github.com/john7440/Distopia/raw/refs/heads/main/docs/09-Infographies/acces-interdit.html)

Pour avancer scène par scène, faites un clic droit sur **Fichier HTML interactif**, choisissez **Enregistrer le lien sous…** et ouvrez le fichier `.html` dans votre navigateur

### L’authentification et les autorisations

L’authentification établit l’identité d’Alice. Spring Security vérifie ensuite ses autorisations pour l’action demandée. Alice peut réserver un billet, mais la gestion des séances exige le rôle administrateur

**Dans le code** · [`SecurityConfig.java`](https://github.com/john7440/Distopia/blob/main/src/main/java/fr/fms/Distopia/config/SecurityConfig.java) · [Consulter les tests d’accès](https://github.com/john7440/Distopia/blob/main/src/test/java/fr/fms/Distopia/config/SecurityConfigTest.java)

---

[← Les coulisses d’une réservation](https://github.com/john7440/Distopia/wiki/05-Les-coulisses-d%E2%80%99une-r%C3%A9servation) · [Programme](https://github.com/john7440/Distopia/wiki/Les-coulisses-de-Distopia) · [Le film disparu →](https://github.com/john7440/Distopia/wiki/07-Le-film-disparu)
