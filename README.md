# Kuna

**Boîte à outils gratuite et ultra légère pour les joueurs d'Apex Legends et les créateurs de contenu.**
Écrite en Rust : un seul petit `.exe` (~10 Mo), **0 % de CPU au repos**, aucune installation, aucun compte, aucune pub.

> 🇬🇧 *Free and lightweight toolkit for Apex Legends players and content creators: OBS rank overlay and keyboard/mouse
> overlay (drag-and-drop into OBS), session/RP tracker, graphics settings, clip manager (rename, duplicates, 9:16 export)
> and sensitivity converter. Single ~10 MB executable that updates itself, 0 % CPU when idle.*

![Kuna : accueil](captures/accueil.png)

## Fonctions

Quatre catégories, dans le menu flottant à gauche :

| Catégorie | Ce que ça fait |
|---|---|
| **Accueil** | Ta carte de profil Apex (pseudo, icône de ta légende, rang, RP de la session), les nouveautés de Kuna avec une alerte quand une mise à jour sort, et l'accès rapide aux outils. |
| **OBS** | Deux overlays pour ton stream, en sources « Navigateur » à fond transparent. **Rang** : ton rang, tes RP et ceux de la session, mis à jour tout seuls. **Clavier et souris** : tes touches, tes clics, ta molette et ta souris en direct, 9 thèmes (Classique, Kawaii, Chat, Gothic, iPhone, Apex, Valorant, Minecraft, Néon) ou ton propre thème (couleur, touches placées librement, souris dessinée, images et GIF), 6 traînées et l'effet **Super Glide**. Tout se règle dans Kuna, avec un aperçu en direct. |
| **Apex** | Ton rang, tes RP, ton niveau, le **gain/perte de RP de la session** en direct, un graphique et un bilan jour par jour. **Graphismes** : un éditeur en trois colonnes (catégories, réglages, détails) avec un aperçu avant/après pour chaque option : FOV jusqu'à 120, résolution étirée, budget de textures, filtrage, ombres, effets, mode d'affichage, préréglages Compétitif / Équilibré / Qualité. Kuna modifie seulement les fichiers de réglages du jeu (jamais pendant une partie), garde une sauvegarde avant chaque changement et peut tout remettre d'origine. **ÉclatPlus** : des couleurs plus vives (Éclat numérique NVIDIA ou Saturation AMD) sur l'écran de ton choix, jusqu'à 200 avec l'éclat extra. |
| **Boîte à outils** | **Clips** : trie tes clips (ShadowPlay, OBS, Medal…) en sessions, **renomme en masse** (annulable), trouve les **doublons** et **exporte en vertical 9:16** pour TikTok / Shorts / Reels. **Sensibilité** : convertit ta sensi depuis Valorant, CS2, Overwatch 2, CoD… vers Apex (et inversement), avec le cm/360 et l'eDPI. **Sons de clavier** : un son de vrai clavier à chaque appui (12 claviers au choix), **jamais quand la touche reste enfoncée**. **Sons de souris** : un son à chaque clic (5 souris au choix), jamais quand le bouton reste enfoncé, avec en option le relâchement et la molette. **Coach** : ta séance d'entraînement du jour (KovaaK's, Quake Live, Apex) avec des boutons pour ouvrir chaque exercice, l'analyse de tes erreurs (overflick, underflick, hésitation, fatigue…) suivie sur 14 jours, et l'analyse d'une **vidéo KovaaK's ou Quake Live** que tu glisses dans Kuna (note de S à D, tes fautes avec leur preuve et un replay annoté) et, pour **Apex**, l'analyse d'un match déjà enregistré, même long : tes duels sur de vrais ennemis, tes balles touchées (vidéo en 1080p ou plus), ta précision, ton délai avant de tirer et ton strafe. |

**En arrière-plan** : fermer la fenêtre garde Kuna près de l'horloge (clic sur l'icône pour le rouvrir, clic droit pour le quitter). Les sons, les overlays OBS et ÉclatPlus continuent ; Kuna arrête de dessiner et met en pause le suivi du rang tant que tu ne le regardes pas.

### 100 % sans risque pour l'anti-triche
Kuna **ne touche jamais au jeu** : pas de lecture mémoire, pas d'injection, pas de macro, pas d'overlay dans le jeu.
L'overlay clavier lit tes touches et ta souris de façon passive (Raw Input de Windows, comme les overlays d'entrées connus) :
rien n'est bloqué, envoyé au jeu ni enregistré, et la lecture ne tourne que pendant que l'overlay clavier ou les sons de clavier et de souris sont activés.
ÉclatPlus utilise le réglage du pilote de ta carte graphique, le même que le panneau NVIDIA ou AMD : rien n'entre dans le jeu.
Les stats viennent de l'API publique [Apex Legends Status](https://apexlegendsapi.com). Les clips sont de simples fichiers sur ton disque.

## Installation

1. Télécharge la dernière version dans l'onglet [**Releases**](../../releases) : `kuna-windows-x64.exe` pour Windows
   (ou l'archive macOS / Linux).
2. Lance-le. Sous Windows, Kuna propose de **s'installer sur ton PC** : il se range dans `AppData\Local\Programs\Kuna`
   (sans droits administrateur), crée un raccourci sur le bureau et dans le menu Démarrer, et apparaît dans
   Paramètres → Applications pour le désinstaller. Tu peux aussi refuser et le lancer directement depuis le fichier.

> Windows SmartScreen peut afficher « Windows a protégé votre ordinateur » parce que l'exe n'est pas signé :
> clique sur *Informations complémentaires* → *Exécuter quand même*.

### Première configuration (stats + overlay)
Au premier lancement, un **guide de démarrage** t'accompagne pas à pas : pseudo, création de la clé API gratuite
(textes à copier, liaison Discord, test de la clé), overlay OBS et dossier de clips. Tu peux le relancer à tout
moment dans Réglages → Recommencer, ou tout réinitialiser si quelque chose a bugué.

En résumé :
1. Crée une clé API gratuite sur **[portal.apexlegendsapi.com](https://portal.apexlegendsapi.com/)**.
2. Dans **Réglages** (dernière icône du menu à gauche), colle ta clé, ton pseudo EA / PSN / Xbox et ta plateforme.
3. **Accueil** ou **Apex** → *Démarrer le suivi*.

### Ajouter l'overlay dans OBS / Streamlabs
1. **OBS** → *Rang et RP* : l'aperçu montre exactement ce qu'OBS affichera.
2. Attrape la tuile **Glisse-moi dans OBS** (ou *compacte*, ou *plus grande*) et lâche-la sur la fenêtre d'OBS :
   la source Navigateur est créée toute seule, à la bonne taille, et l'overlay se lancera avec Kuna.
3. Streamlabs ou autre : *Copier l'adresse* (par défaut `http://127.0.0.1:7878/`), largeur 480, hauteur 120.
   Options d'URL : `?compact=1` (sans le pseudo), `?scale=1.5` (plus grand), `?hide_delta=1` (cache les RP de la session).

### Ajouter l'overlay clavier
1. **OBS** → *Clavier et souris* : l'aperçu (autocollants et GIF animés compris) réagit à tes touches.
2. Attrape la tuile **Glisse-moi dans OBS** et lâche-la sur la fenêtre d'OBS : la source est créée toute seule.
3. Streamlabs ou autre : *Copier l'adresse* (`http://127.0.0.1:7689/`, largeur 700, hauteur 340, `?scale=1.5` pour plus grand).
   TikTok Live Studio : *Fenêtre fond vert* ouvre une petite fenêtre à capturer.
4. Tu utilisais l'ancien *Overlay Keyboard* (`bridge.exe`) ? *Réglages* → *Reprendre mon ancien overlay* : Kuna reprend tes réglages,
   tes thèmes et tes images. Même port qu'avant : tes sources OBS restent bonnes (ferme l'ancienne fenêtre noire).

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

Les icônes sont dessinées en vectoriel et l'appli utilise Segoe UI, déjà présente sur Windows. Seuls les autocollants
des thèmes de l'overlay clavier (Gothic, Minecraft, Chat, Kawaii) sont embarqués.

## Pourquoi c'est léger
- **Rust** compilé en natif, pas de navigateur embarqué (pas d'Electron).
- L'interface ([egui](https://github.com/emilk/egui)) ne se redessine **que quand tu interagis** : 0 % CPU quand tu ne touches à rien.
- Le suivi dort entre deux requêtes (une toutes les 2 min par défaut), l'overlay est un mini serveur local qui ne fait rien tant qu'OBS ne demande rien.
- La RAM affichée (70 à 140 Mo sous Windows selon la carte graphique) vient surtout du pilote graphique OpenGL ; l'appli elle-même en utilise une petite partie.

## Vie privée
- Aucune télémétrie, aucun compte. La réponse à « Où nous as-tu connus ? » reste sur ton PC. Seule exception : l'entraînement du coach, que tu acceptes avant d'utiliser l'analyse vidéo (ci-dessous).
- Ta clé API et ton pseudo restent sur ton PC (`%LOCALAPPDATA%\kuna`, dans le dossier AppData\Local de ta session Windows) et ne sont envoyés qu'à l'API Apex Legends Status.
- Les overlays n'écoutent que sur `127.0.0.1` : personne d'autre sur le réseau ne peut y accéder.
- L'overlay clavier n'enregistre aucune touche : elles partent seulement vers OBS sur ton PC et l'aperçu de Kuna.
- Sons de clavier et de souris : Kuna joue seulement le son, tes touches et tes clics ne sont ni enregistrés ni envoyés.
- Au démarrage, Kuna demande à GitHub le numéro de la dernière version (aucune donnée envoyée). Sous Windows, s'il y en a une nouvelle,
  il télécharge le nouvel exe depuis la page des versions, vérifie son empreinte SHA-256 et remplace l'ancien : elle sert au
  prochain lancement. Désactivable dans Réglages → À propos.
- L'icône de ta légende est téléchargée depuis l'API Apex Legends Status.
- Coach : l'analyse de tes vidéos et de tes flicks se fait sur ton PC. Ta vidéo entière n'est jamais envoyée.
- Analyse Apex : elle lit un clip que tu as déjà enregistré, après ta partie. Rien ne tourne pendant que tu joues et rien ne lit le jeu. Sur un vrai match, tout se fait sur ton PC sans rien installer de plus ; au terrain d'entraînement, elle utilise Ollama et un modèle de vision installés sur ton PC. Comme pour les autres jeux, ses chiffres et ses extraits partent pour entraîner le coach (ci-dessous).
- Au premier usage de l'analyse vidéo (Windows), Kuna télécharge le coach depuis la page des versions et vérifie son empreinte SHA-256. Le coach ne se lance que depuis Kuna.

### Coach : condition pour utiliser l'analyse vidéo
Le coach apprend avec les vidéos des joueurs. Avant ta première analyse, Kuna t'explique ce qui sera envoyé et te demande ton accord (**J'accepte** ou **Non merci**). Sans accord, l'analyse vidéo reste verrouillée ; le reste de Kuna marche normalement. Si tu as moins de 15 ans, demande l'accord d'un parent avant d'accepter.

Après chaque vidéo analysée, Kuna envoie :
- **les chiffres de l'analyse** (environ 40 Ko pour 2 minutes) : notes du coach (aim, réactivité, strafe), fautes trouvées, mesures du clip (temps sur la cible, réaction, avance ou retard du viseur, demi-tours, strafes), et image par image des **nombres** (écart entre ton viseur et la cible, taille de la cible, vitesse de la caméra), plus les images par seconde, la durée, le format, les versions de Kuna et du coach, le jour ;
- **jusqu'à 3 extraits de 1,4 seconde** (640 pixels de large, sans son) : les passages où tu te trompes le plus. **Ce sont des images de ton jeu** : tout ce qui est à l'écran pendant ces 1,4 s part avec (pseudo, chat, notification…) ;
- un **identifiant tiré au hasard** sur ton PC, qui ne dit rien de toi et sert seulement à supprimer tes envois.

Pour Apex, les chiffres sont ceux de tes duels (moments, nombre de tirs, balles touchées, délai avant le premier tir, strafe, position de l'ennemi à l'écran au premier tir) ou, au terrain d'entraînement, de chaque tir (écart entre ton viseur et l'ennemi, mouvement). Les extraits sont pris dans la vidéo que tu as enregistrée, sur tes duels ou tirs les moins réussis.

**Jamais envoyé** : ta vidéo entière, le nom du fichier, ton compte, ton e-mail, tes réglages. Kuna ne lit jamais le jeu.
Tout est stocké chez Cloudflare (chiffres dans une base D1, extraits dans un espace R2 privé) sur le compte du développeur de Kuna. Ça sert uniquement à entraîner, améliorer et vérifier l'IA du coach, n'est ni vendu ni partagé, et est gardé jusqu'à ce que tu le supprimes.
**Retirer ton accord** : bouton **Retirer mon accord et tout supprimer** dans la carte « Entraînement du coach ». Tout ce que tu as envoyé est effacé et l'analyse vidéo se reverrouille.
Ton adresse IP passe forcément par le réseau pour joindre le serveur ; elle n'est pas enregistrée avec tes envois.

## Un bug, une idée ?
Ouvre une [*issue*](../../issues) : rapports de bug et idées sont les bienvenus.

## Licence
Kuna est **gratuit** mais **pas open source** : tu peux l'utiliser librement, mais pas le revendre, le modifier ni le décompiler. Voir [LICENSE](LICENSE).
Kuna utilise des bibliothèques libres, listées avec leurs licences dans `THIRD_PARTY_LICENSES.txt` (fourni avec l'appli).

*Projet de fan, non affilié à Electronic Arts ni à Respawn Entertainment. Apex Legends est une marque d'Electronic Arts Inc.*
