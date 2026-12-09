# Kuna

**Boîte à outils gratuite et ultra légère pour les joueurs d'Apex Legends et les créateurs de contenu.**
Écrite en Rust : un seul petit `.exe` (~6 Mo), **0 % de CPU au repos**, aucune installation, aucun compte, aucune pub.

> 🇬🇧 *Free and lightweight toolkit for Apex Legends players and content creators: OBS rank overlay,
> session/RP tracker, clip manager (rename, duplicates, 9:16 export) and sensitivity converter. Single ~6 MB executable, 0 % CPU when idle.*

![Kuna : accueil](captures/accueil.png)

## Fonctions

| Catégorie | Ce que ça fait |
|---|---|
| **Accueil** | Ton rang et ta session en un coup d'œil, l'accès rapide aux outils et une liste « Bien démarrer ». |
| **Stats & session** | Ton rang, tes RP, ton niveau, le **gain/perte de RP de la session** en direct, un graphique et un bilan jour par jour. |
| **Overlay OBS** | Une source « Navigateur » à fond transparent pour ton stream : rang, RP et RP de la session, mise à jour toute seule. |
| **Clips** | Trie tes clips (ShadowPlay, OBS, Medal…) en sessions, **renomme en masse** (annulable), trouve les **doublons** exacts et **exporte en vertical 9:16** pour TikTok / Shorts / Reels. |
| **Sensibilité** | Convertit ta sensi depuis Valorant, CS2, Overwatch 2, CoD… vers Apex (et inversement), calcule le cm/360 et l'eDPI, garde la même visée en changeant de DPI. |

### 100 % sans risque pour l'anti-triche
Kuna **ne touche jamais au jeu** : pas de lecture mémoire, pas d'injection, pas de macro, pas d'overlay dans le jeu.
Les stats viennent de l'API publique [Apex Legends Status](https://apexlegendsapi.com). Les clips sont de simples fichiers sur ton disque.

## Installation

1. Télécharge la dernière version dans l'onglet [**Releases**](../../releases) (Windows, macOS ou Linux).
2. Décompresse et lance `kuna`. C'est tout.

> Windows SmartScreen peut afficher « Windows a protégé votre ordinateur » parce que l'exe n'est pas signé :
> clique sur *Informations complémentaires* → *Exécuter quand même*.

### Première configuration (stats + overlay)
1. Crée une clé API gratuite sur **[portal.apexlegendsapi.com](https://portal.apexlegendsapi.com/)**.
2. Dans **Réglages** (dernière icône du menu à gauche), colle ta clé, ton pseudo EA / PSN / Xbox et ta plateforme.
3. **Accueil** ou **Stats & session** → *Démarrer le suivi*.

### Ajouter l'overlay dans OBS / Streamlabs
1. **Overlay OBS** → *Activer l'overlay*.
2. Dans OBS : *Sources* → **+** → *Navigateur* → colle l'adresse affichée (par défaut `http://127.0.0.1:7878/`), largeur 480, hauteur 120.
3. Options d'URL : `?compact=1` (une ligne), `?scale=1.5` (plus grand), `?hide_delta=1` (cache les RP de la session).

### Export vertical (TikTok / Shorts)
Utilise [ffmpeg](https://ffmpeg.org/download.html) (gratuit) s'il est installé. Sous Windows : `winget install Gyan.FFmpeg`.
Les clips exportés vont dans le sous-dossier `vertical`, en 1080×1920, centrés.

## Captures
<img src="captures/sensibilite.png" width="49%"> <img src="captures/reglages.png" width="49%">

## Design
Noir et gris, panneaux en verre transparent (« liquid glass »), menu de catégories en icônes qui flotte à gauche,
couleur d'accent au choix (bleu, orange, rouge, vert) dans Réglages → Apparence. Le verre est calculé de deux façons :
- **Windows 11** : effet *Mica* ou *Acrylic* natif, calculé par la carte graphique (DWM) : presque gratuit.
- **Windows 10, macOS, Linux** (ou au choix) : un fond gris flouté calculé **une seule fois** au démarrage par le processeur
  (quelques millisecondes), puis simplement affiché comme une image.

Aucune image ni police n'est embarquée : les icônes sont dessinées en vectoriel et l'appli utilise Segoe UI, déjà présente sur Windows.

## Pourquoi c'est léger
- **Rust** compilé en natif, pas de navigateur embarqué (pas d'Electron).
- L'interface ([egui](https://github.com/emilk/egui)) ne se redessine **que quand tu interagis** : 0 % CPU quand tu ne touches à rien.
- Le suivi dort entre deux requêtes (une toutes les 2 min par défaut), l'overlay est un mini serveur local qui ne fait rien tant qu'OBS ne demande rien.
- La RAM affichée (70 à 140 Mo sous Windows selon la carte graphique) vient surtout du pilote graphique OpenGL ; l'appli elle-même en utilise une petite partie.

## Vie privée
- Aucune télémétrie, aucun compte.
- Ta clé API et ton pseudo restent sur ton PC (`%APPDATA%\kuna\settings.json`) et ne sont envoyés qu'à l'API Apex Legends Status.
- L'overlay n'écoute que sur `127.0.0.1` : personne d'autre sur le réseau ne peut y accéder.

## Un bug, une idée ?
Ouvre une [*issue*](../../issues) : rapports de bug et idées sont les bienvenus.

## Licence
Kuna est **gratuit** mais **pas open source** : tu peux l'utiliser librement, mais pas le revendre, le modifier ni le décompiler. Voir [LICENSE](LICENSE).
Kuna utilise des bibliothèques libres, listées avec leurs licences dans `THIRD_PARTY_LICENSES.txt` (fourni avec l'appli).

*Projet de fan, non affilié à Electronic Arts ni à Respawn Entertainment. Apex Legends est une marque d'Electronic Arts Inc.*
