**[Les coulisses de Distopia](https://github.com/john7440/Distopia/wiki/Les-coulisses-de-Distopia) · Épisode 02 sur 11 · 20 s**

Comment une affiche devient-elle une semaine de séances ?

![De l’affiche à la séance — L’import TMDB et la programmation](https://raw.githubusercontent.com/wiki/john7440/Distopia/media/02.webp)

[Télécharger le MP4 Full HD](https://raw.githubusercontent.com/john7440/Distopia/main/docs/09-Infographies/de-laffiche-a-la-seance.mp4) · [Fichier HTML interactif](https://github.com/john7440/Distopia/raw/refs/heads/main/docs/09-Infographies/de-laffiche-a-la-seance.html)

Pour avancer scène par scène, faites un clic droit sur **Fichier HTML interactif**, choisissez **Enregistrer le lien sous…** et ouvrez le fichier `.html` dans votre navigateur

### L’import TMDB et la programmation

Distopia importe la fiche du film depuis TMDB et l’associe aux cinémas actifs. Dans cet exemple, trois séances par jour pendant sept jours donnent 21 séances par cinéma. Une nouvelle exécution complète uniquement les créneaux manquants

**Dans le code** · [`SeanceGeneratorService.java`](https://github.com/john7440/Distopia/blob/main/src/main/java/fr/fms/Distopia/service/SeanceGeneratorService.java) · [Explorer les tests du générateur](https://github.com/john7440/Distopia/blob/main/src/test/java/fr/fms/Distopia/service/SeanceGeneratorServiceTest.java)

---

[← La dernière place](https://github.com/john7440/Distopia/wiki/01-La-derni%C3%A8re-place) · [Programme](https://github.com/john7440/Distopia/wiki/Les-coulisses-de-Distopia) · [Une affiche déjà en mémoire →](https://github.com/john7440/Distopia/wiki/03-Une-affiche-d%C3%A9j%C3%A0-en-m%C3%A9moire)
