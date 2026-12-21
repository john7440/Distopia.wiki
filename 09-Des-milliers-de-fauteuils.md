**[Les coulisses de Distopia](https://github.com/john7440/Distopia/wiki/Les-coulisses-de-Distopia) · Épisode 09 sur 11 · 20 s**

Que se passe-t-il quand on importe deux fois le même fichier de cinémas ?

![Des milliers de fauteuils — L’import CSV et les doublons](https://raw.githubusercontent.com/wiki/john7440/Distopia/media/09.webp)

[Télécharger le MP4 Full HD](https://raw.githubusercontent.com/john7440/Distopia/main/docs/09-Infographies/des-milliers-de-fauteuils.mp4) · [Fichier HTML interactif](https://github.com/john7440/Distopia/raw/refs/heads/main/docs/09-Infographies/des-milliers-de-fauteuils.html)

Pour avancer scène par scène, faites un clic droit sur **Fichier HTML interactif**, choisissez **Enregistrer le lien sous…** et ouvrez le fichier `.html` dans votre navigateur

### L’import CSV et les doublons

Distopia repère la ville dans l’adresse et la crée si nécessaire. Pour chaque cinéma, il compare le nom et l’adresse aux données existantes. Dans l’exemple, les 25 lignes du second import sont ignorées

**Dans le code** · [`CinemaCsvImporter.java`](https://github.com/john7440/Distopia/blob/main/src/main/java/fr/fms/Distopia/service/CinemaCsvImporter.java) · [Consulter les tests de l’import CSV](https://github.com/john7440/Distopia/blob/main/src/test/java/fr/fms/Distopia/service/CinemaCsvImporterTest.java)

---

[← Le billet protégé](https://github.com/john7440/Distopia/wiki/08-Le-billet-prot%C3%A9g%C3%A9) · [Programme](https://github.com/john7440/Distopia/wiki/Les-coulisses-de-Distopia) · [Silence, ça tourne ! →](https://github.com/john7440/Distopia/wiki/10-Silence-%C3%A7a-tourne)
