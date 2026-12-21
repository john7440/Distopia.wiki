## Un fauteuil, deux demandes

Comment vérifier que la dernière place ne sera vendue qu’une seule fois ? Le [test de concurrence MariaDB](https://github.com/john7440/Distopia/blob/main/src/test/java/fr/fms/Distopia/integration/mariadb/MariaDbReservationConcurrencyIntegrationTest.java) met deux demandes en concurrence sur une base de test. L’[épisode 01](https://github.com/john7440/Distopia/wiki/01-La-derni%C3%A8re-place) montre ce que voient les deux spectateurs

## Quatre vérifications en parallèle

Le [workflow GitHub Actions](https://github.com/john7440/Distopia/blob/main/.github/workflows/ci.yml) s’exécute pour les envois sur `main` et `01-dev`, les pull requests et les lancements manuels

| Tâche | Ce qu’elle vérifie |
| --- | --- |
| Compilation et tests | Maven exécute les tests, dont les parcours Selenium. SpotBugs et FindSecBugs analysent le code |
| MariaDB | Les réservations concurrentes, les contraintes d’unicité et les inscriptions simultanées |
| MongoDB | L’enregistrement et la lecture du journal des imports |
| Docker | La construction de l’image, le démarrage des trois conteneurs et la réponse de `/index` |

[Voir les exécutions de la CI](https://github.com/john7440/Distopia/actions/workflows/ci.yml) · [Regarder Silence, ça tourne !](https://github.com/john7440/Distopia/wiki/10-Silence-%C3%A7a-tourne)

## Rejouer un test en local

Avec Java 17, depuis la racine du dépôt sous PowerShell, ciblez les tests du service de réservation

```powershell
.\mvnw.cmd test "-Dtest=ReservationServiceTest"
```

Pour les tests d’intégration, préparez les bases isolées avec [Compose pour les tests](https://github.com/john7440/Distopia/blob/main/compose.test.yaml) et suivez les procédures [MariaDB](https://github.com/john7440/Distopia#tests-dintégration-mariadb) et [MongoDB](https://github.com/john7440/Distopia#tests-dintégration-mongodb)

## Accessibilité

Essayez de choisir un cinéma sans souris. Dans le champ de recherche, utilisez les flèches pour parcourir les suggestions, Entrée pour valider et Échap pour fermer la liste

[Consulter les audits Lighthouse et axe-core](https://github.com/john7440/Distopia/blob/main/docs/lighthouse/lighthouse-README.md) · [Voir la gestion du clavier](https://github.com/john7440/Distopia/blob/main/src/main/resources/static/js/cinema-picker.js)
