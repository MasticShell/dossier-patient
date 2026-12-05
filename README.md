# Dossier patient — Urgences

Application web monopage autonome (un seul fichier HTML/CSS/JS) destinée au suivi rapide des dossiers patients en médecine d'urgence, compatible PC, téléphone et tablette. L'interface applique les spécifications ergonomiques et design Material Design 3 et fonctionne intégralement hors ligne, sans base de données externe ni installation.
Elle permet de pallier les limites de certains logiciels hospitaliers (pertes de saisie, déconnexions rapides après inactivité) en préparant ses notes dans une interface légère et hors ligne avant de les copier-coller dans le DPI en fin de première vue.

## Avertissement

Cet outil est une aide à l'organisation personnelle et à la prise de notes pendant la garde. Il remplace simplement le bloc-notes utilisé habituellement, mais pas un dossier patient informatisé (DPI) certifié. Les données étant stockées localement ou dans des fichiers `.json` gérés par l'utilisateur, il appartient à chaque praticien de respecter la confidentialité des données médicales (RGPD), d'anonymiser les saisies si nécessaire et de purger les dossiers en fin de vacation.
Cet outil n'est pas moins sécurisé que l'usage du bloc-notes, mais ne l'est pas non plus davantage. Il permet simplement une meilleure organisation de la prise de notes.
La synchronisation automatique du fichier `.json` contenant les données patient permet un accès depuis les différents ordinateurs du service, tant qu'il y a un accès au même dossier partagé. Une reconnexion manuelle est nécessaire par mesure de sécurité quand une connexion est effectuée sur un nouveau PC, afin de ne pas accidentellement écraser une sauvegarde en cours.

## Fonctionnalités

### Gestion de file active, identité et tri
* **Date de naissance et âge automatique** : saisie de la date de naissance avec calcul exact de l'âge (années, années bissextiles, mois/jours sous 1 an, blocage des dates futures) ou saisie manuelle d'un âge estimé.
* **Repérage spatial et gravité** : attribution d'un box ou secteur et d'une pastille de tri à 5 niveaux (Blanc, Vert, Orange, Rouge, Noir) avec double contour haute visibilité.
* **Filtrage instantané** : recherche textuelle (box, nom, âge, date de naissance `JJ/MM/AAAA` ou `AAAA-MM-JJ`, motif) et filtres rapides par statut (**Tous**, **Présents**, **Attente**, **Sortis**).
* **Tri multi-critères** : classement ascendant ou descendant par heure d'arrivée, niveau de gravité, numéro de box ou nom de famille.
* **Archivage et suppression sécurisée** : possibilité de barrer un patient après avoir traité le cas, et suppression avec annulation possible pendant 7 secondes.

### Dossier clinique, Vue globale et suivi paraclinique
* **Vue globale par défaut (1re position)** : synthèse compacte en **1 colonne** des rubriques renseignées (rendu mis en forme, cases à cocher cliquables directement en lecture, sélection de texte préservée), bandeau **Constantes** repliable en pastilles, puces `+ Rubrique` pour les champs vides, bascule **Synthèse / Afficher vides**, et édition inline confortable (1 seule rubrique ouverte à la fois, `Échap` pour fermer).
* **Navigation par onglets personnalisable** : 12 rubriques cliniques (*Motif, Anamnèse, Antécédents, Allergies, Mode de vie, Traitement, Examen, Bilan, Évolution, Conclusion, CAT, Sortie*) et **Vue globale**. **Anamnèse** est placée en 2e rubrique clinique par défaut, et l'ordre de **tous les onglets** est modifiable dans les **Paramètres** (glisser-déposer `⋮⋮` ou `↑`/`↓`) puis **enregistré dans le fichier JSON**.
* **Éditeur WordPad / Markdown intégré** : édition visuelle en direct (WYSIWYG) sans dépendance externe (*Gras, Italique, Souligné, Barré, Sous-titre, Listes à puces / numérotées, Checklist, Séparateur, Effacer le formatage*), raccourcis clavier (`Ctrl+B/I/U`, `Ctrl+Shift+X`) et raccourcis Markdown à la volée (`**`, `*`, `~~`, `# `, `## `, `- `, `1. `, `[ ] `, `[x] `, `---`), stockage Markdown propre et nettoyage automatique du copier-coller.
* **Suivi des examens** : puces interactives à trois états (neutre, en attente, vu/fait) pour la **Biologie**, l'**ECG**, l'**Imagerie** et les **Avis**.
* **Constantes vitales** : grille dédiée (PA, FC, SpO2, T°, FR, HGT, EVA), accessible depuis la Vue globale (bandeau compact dépliable) et en tête de l'onglet *Examen clinique*.
* **Traçabilité et séparation des allergies** : distinction entre **allergies médicamenteuses** (seules à déclencher l'alerte rouge : liste, en-tête, onglet, bandeau en tête de Vue globale et encadré d'impression, avec case *Aucune allergie médicamenteuse*) et **allergies alimentaires / environnementales** (affichage neutre, sans alerte).

### Paramètres, impression et sauvegarde JSON
* **Menu Paramètres (`Alt + ,`)** : centralise les thèmes (**Clair**, **Sombre** et **AMOLED** avec contrôles natifs sombres), le **format de copie** vers le presse-papiers (**Texte brut** par défaut pour les DPI, **Texte riche** ou **Markdown**) et l'**ordre des onglets**.
* **Export et impression** : copie de l'observation structurée dans le format choisi (dans l'ordre personnalisé des rubriques), impression d'un dossier individuel ou de l'ensemble de la relève avec mise en forme noir et blanc dédiée (`☐` / `☑`).
* **Persistance et portabilité JSON (`version: 2`)** : sauvegarde automatique dans le `localStorage`, export/import manuel au format `.json`, et **liaison directe vers un fichier `.json` local** (Chrome / Edge sur PC). Les anciens fichiers `.json` issus de la `v1.0.0` sont rejetés explicitement pour éviter toute perte d'alerte d'allergie médicamenteuse.
* **Pastille de synchronisation 3 états (PC & mobile)** : orange pulsant pendant la sauvegarde/synchro, verte une fois enregistré, rouge en cas d'erreur, lisible aussi sur mobile avec détail horodaté au clic.

## Installation et utilisation

### Utilisation locale (poste unique)
1. Télécharger `Dossier patient.html` depuis la page **Releases** de ce dépôt.
2. Ouvrir le fichier directement dans un navigateur web récent :
   * **Chrome / Edge (PC)** : toutes les fonctionnalités, y compris la synchronisation directe avec un fichier `.json` (*File System Access API*).
   * **Firefox, Brave (par défaut) et mobile (Android / iOS)** : fonctionnement complet avec `localStorage` et **Import / Export** manuel *(ces navigateurs ne proposent pas l'écriture directe sur fichier local via la File System Access API)*.

### Accès et partage sur réseau local (LAN)
L'architecture sans dépendances et le format d'échange `.json` permettent d'utiliser l'outil sur plusieurs postes ou terminaux mobiles connectés au même réseau local :

* **Via un dossier réseau partagé (SMB / lecteur réseau)** : placer le fichier HTML et les sauvegardes `.json` dans un répertoire partagé du réseau local. N'importe quel poste autorisé peut ouvrir l'application et charger l'état le plus récent via **Ouvrir JSON** (Chrome/Edge) ou **Import** / **Export**.
* **Via un micro-serveur HTTP local (multi-appareils : PC, tablette, smartphone)** : lancer un serveur web léger dans le dossier contenant le fichier HTML :
  ```bash
  python -m http.server 8000
  ```
