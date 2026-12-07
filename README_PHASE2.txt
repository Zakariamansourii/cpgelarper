MPSI ACADEMIC OS — PHASE 2
==========================

Objectif de cette version
-------------------------
La structure est recentrée sur le programme officiel : il devient la source des cours, des travaux, des séances et des statistiques.

Navigation
----------
- Accueil
- Programme (accès direct dans la navigation principale)
- Journal / séances
- Cours & travaux
- Calendrier
- Plus : rétrospection générale et hebdomadaire, planification de la semaine, demi-trimestre et trimestre, statistiques détaillées.

Programme
---------
- L'arborescence importée (matières, chapitres et sous-parties) est affichée dans la page Programme.
- Les données restent enregistrées dans le stockage local du navigateur.
- Les cours sont issus du programme enregistré. L'ajout libre d'un cours a été retiré de l'interface.
- Le statut et la date de révision d'un chapitre sont modifiables depuis le programme.
- Un TD est associé automatiquement à chaque cours lors de l'import.

Relations entre données
-----------------------
- La planification hebdomadaire propose uniquement les cours enregistrés dans le programme.
- Chaque nouveau travail (TD, DM, DS, khôlle, problème, autre) doit être rattaché à un chapitre du programme.
- Une séance doit être associée à un cours, un travail ou un élément planifié.
- Les liens cours/travaux/séances permettent de calculer les statistiques par matière et par chapitre.

Rétrospection et graphiques
---------------------------
- Rétrospection générale : temps, séances, progression des cours et travaux terminés.
- Graphique de répartition du temps par matière.
- Graphique de tendance sur quatre semaines.
- Liste des difficultés/erreurs signalées dans les séances.
- Rétrospection hebdomadaire distincte de la planification : temps prévu/réalisé, objectifs cochés, séances et bilan personnel enregistrable.
- Statistiques détaillées conservées dans leur page dédiée.
- Demi-trimestre et trimestre calculés à partir des dates définies dans Programme.

Données et compatibilité
------------------------
- Même clé localStorage que la version précédente : mpsi_academic_os_v1.
- Migration de schéma vers la version 3 sans effacer les tableaux existants.
- Export JSON recommandé avant mise à jour.
- Les données locales sont propres au navigateur et à l'appareil. Pour retrouver les mêmes données sur un autre appareil, exporter puis importer la sauvegarde.
- Aucun compte, API, CDN, police distante ou service payant ajouté.

Installation sur GitHub Pages
-----------------------------
1. Dans l'ancienne application, cliquer sur Exporter et conserver le fichier JSON.
2. Décompresser l'archive.
3. Dans le dépôt GitHub Pages, remplacer index.html, sw.js, manifest.webmanifest et les icônes par ceux de cette archive.
4. Ajouter/remplacer le dossier js/ (dont programme-import.js) et le dossier data/.
5. Commit les modifications.
6. Ouvrir le site et faire Ctrl+F5. Si l'ancienne version reste affichée, fermer puis rouvrir l'onglet afin que le nouveau service worker prenne le relais.
7. Vérifier Programme. Si les chapitres ne sont pas encore présents, charger le programme et confirmer la fusion.

Tests effectués
---------------
- Syntaxe JavaScript vérifiée avec Node.js pour le script principal, programme-import.js et sw.js.
- Structure HTML vérifiée pour les identifiants utilisés par les nouvelles vues.
- Archive ZIP vérifiée.
- Pas de test end-to-end dans un vrai navigateur effectué ici : vérifier les formulaires et la navigation après déploiement.
