MPSI ACADEMIC OS — PHASE 1 + IMPORT DU PROGRAMME OFFICIEL

FICHIERS
- index.html : site existant, conservé et étendu.
- data/programme.json : structure hiérarchique du programme officiel MPSI fourni.
- js/programme-import.js : aperçu, fusion sans doublons, migration/liaison cours-TD et sélecteurs programme/journal.

INSTALLATION GITHUB PAGES
1. Fais une sauvegarde JSON depuis ton site actuel (bouton Exporter).
2. Décompresse cette archive.
3. Dans ton dépôt GitHub cpgecheck, remplace index.html et ajoute les dossiers data/ et js/ avec leur contenu.
4. Commit/push. Ne supprime pas les autres fichiers du dépôt (manifest, service worker, icônes) s'ils existent.
5. Recharge le site avec Ctrl+F5.
6. Ouvre Programme > Charger mon programme, vérifie l'aperçu, puis clique Fusionner et enregistrer.

DONNEES ET CONFIDENTIALITE
- Les données personnelles restent dans localStorage du navigateur, même clé historique mpsi_academic_os_v1.
- Migration de schéma vers version 2 sans changer la clé de stockage.
- Avant import, une copie exacte des données est enregistrée localement et peut être restaurée avec Annuler le dernier import.
- data/programme.json est le fichier source structuré fourni dans le dépôt. Une copie identique est embarquée dans js/programme-import.js : le bouton Charger ne déclenche aucun fetch/XHR ni appel API.
- Aucun CDN, aucune police distante, aucune bibliothèque tierce ou télémétrie ajoutée.

COMPORTEMENT
- Chaque cours importé ou ajouté manuellement reçoit un TD associé automatiquement, à faire.
- Le numéro de TD n'est pas inventé : le document officiel ne fournit pas de fiches TD numérotées.
- La planification hebdomadaire se fait via une liste de cours enregistrés.
- Le journal demande le cours, TD, travail ou élément du programme du jour auquel rattacher la séance.
- L'import fusionne par matière + numéro + titre normalisé et ne remplace pas les statuts, notes ou dates de révision existants.

LIMITES DE CETTE PHASE
- Import automatique fourni pour le programme officiel joint (JSON local).
- Le parseur générique texte est inclus dans window.MPSIProgramParser pour une extension ultérieure.
- PDF/DOCX/XLSX/OCR, éditeur d'arbre avancé, événements datés, chrono, IndexedDB, révisions espacées et phases 2-5 ne sont pas encore inclus.
- sw.js : met en cache les fichiers locaux de l’application pour la disponibilité hors ligne après la première visite en ligne.
- Navigation mobile réduite à Accueil, Aujourd'hui, Cours/Travaux, Calendrier et Plus ; icônes SVG locales.
- Régularité : série actuelle, meilleure série et nombre total de jours actifs. Un jour actif signifie au moins une séance enregistrée.

- manifest.webmanifest, icon-192.png, icon-512.png et apple-touch-icon.png : ressources PWA locales mises en cache.
