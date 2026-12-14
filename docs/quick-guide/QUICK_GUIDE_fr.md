<p align="center"><img src="../img/logo.png" width="96" alt="SmartAstro logo"></p>

<h1 align="center">SmartAstro · Guide rapide</h1>

<p align="center"><b>D'une image empilée de votre télescope intelligent à une astrophoto terminée en quelques clics.</b><br>
Exemple tout au long de ce guide : <b>NGC 2237, la nébuleuse de la Rosette</b>, prise bi-bande, finalisée avec le look Hubble <b>« Soft »</b>.</p>

🌐 [English](README.md) · [Deutsch](QUICK_GUIDE_de.md) · [Español](QUICK_GUIDE_es.md) · [Français](QUICK_GUIDE_fr.md) · [简体中文](QUICK_GUIDE_zh.md)

---

## Sommaire

- [1. Avant de commencer](#1-avant-de-commencer)
- [2. Premier démarrage](#2-premier-démarrage)
  - [2.1 Choisir la langue](#21-choisir-la-langue)
  - [2.2 Programmes externes](#22-programmes-externes)
- [3. Voie 1 : la voie rapide (flux automatique)](#3-voie-1--la-voie-rapide-flux-automatique)
  - [3.1 Ouvrir votre image](#31-ouvrir-votre-image)
  - [3.2 Lancer le flux automatique](#32-lancer-le-flux-automatique)
  - [3.3 Enregistrer et exporter](#33-enregistrer-et-exporter)
- [4. Voie 2 : étape par étape](#4-voie-2--étape-par-étape)
  - [4.1 Comment fonctionne une étape](#41-comment-fonctionne-une-étape)
  - [4.2 La dernière étape : enregistrer le résultat](#42-la-dernière-étape--enregistrer-le-résultat)
- [5. Bon à savoir](#5-bon-à-savoir)

---

## 1. Avant de commencer

Téléchargez le dernier `SmartAstro.exe` depuis la page **Releases** de ce dépôt et lancez-le d'un double-clic. Aucune installation n'est nécessaire.

> **Windows SmartScreen :** SmartAstro est un programme gratuit et n'est pas signé avec un certificat payant. Au premier démarrage, Windows peut afficher *« Windows a protégé votre ordinateur »*. Cliquez sur **Informations complémentaires** puis sur **Exécuter quand même**. Il suffit de le faire une seule fois.

Ce qu'il vous faut : une image empilée de votre télescope intelligent (FITS, TIFF, PNG ou JPG). Un fichier FITS tout droit sorti du télescope (encore *linéaire*, donc très sombre) donne les meilleurs résultats.

<!-- pagebreak -->

## 2. Premier démarrage

Au tout premier démarrage, SmartAstro pose deux courtes questions. Ensuite, il s'ouvre toujours directement sur la fenêtre principale.

### 2.1 Choisir la langue

<img src="../img/fr/first_language.png" align="right" width="340" alt="2.1 Choisir la langue">

Choisissez votre langue dans la liste et confirmez. Vous pouvez la changer à tout moment dans **Réglages › Langue** (prise en compte après un redémarrage).

### 2.2 Programmes externes

SmartAstro fait l'essentiel du travail tout seul. Quelques étapes peuvent en plus utiliser des programmes connus, gratuits ou payants. Au premier démarrage, SmartAstro les cherche sur votre ordinateur et affiche ce qu'il a trouvé :

<p align="center"><img src="../img/fr/first_found.png" width="400" alt="2.2 Programmes externes"> <img src="../img/fr/tools_dialog.png" width="470" alt="2.2 Programmes externes"></p>

- ✓ vert : trouvé et prêt à l'emploi.
- ✗ rouge : introuvable. Le lien **Télécharger** ouvre la page de l'éditeur. Toutes les étapes fonctionnent aussi sans ces programmes ; vous avez simplement moins d'outils au choix.
- RC Astro est un produit payant et entièrement facultatif.

Cliquez sur **Continuer vers les réglages** et la fenêtre **Programmes externes** s'ouvre. Vous pouvez y vérifier ou modifier les chemins. **Chercher** relance la recherche, **…** permet de choisir le fichier du programme à la main et **Tester** traite une petite image de test pour vérifier que tout fonctionne. Cette fenêtre se rouvre à tout moment via **Réglages › Programmes externes**.

<!-- pagebreak -->

## 3. Voie 1 : la voie rapide (flux automatique)

Le flux automatique exécute toutes les étapes tout seul, toujours avec les valeurs que SmartAstro mesure sur votre image. C'est le chemin le plus rapide vers un bon résultat.

### 3.1 Ouvrir votre image

<img src="../img/quick/fr/start_page.png" align="right" width="440" alt="3.1 Ouvrir votre image">

**Faites simplement glisser votre fichier sur la fenêtre**, ou cliquez sur le grand champ au centre. Vous pouvez aussi utiliser **Fichier › Ouvrir image(s)** (Ctrl+O).

Les images bi-bande sont reconnues d'après le fichier. Le look Hubble est alors activé automatiquement ; pour un seul fichier bi-bande, SmartAstro choisit la variante **Soft**.

### 3.2 Lancer le flux automatique

Le flux automatique peut être lancé à deux endroits :

| Où | Bouton |
|---|---|
| Barre de menus, toujours visible | <img src="../img/quick/fr/btn_auto.png" height="30" alt="3.2 Lancer le flux automatique"> |
| Page d'accueil, avant d'ouvrir une image | **Lancer le flux automatique** |

<img src="../img/quick/fr/auto_dialog.png" align="right" width="440" alt="3.2 Lancer le flux automatique">

La fenêtre du flux automatique s'ouvre :

1. **Choisir des fichiers …** ou **Choisir un dossier …** : une image ou tout un dossier de fichiers FITS. Les fichiers d'un même objet pris avec des filtres différents sont combinés en une seule image.
2. Choisissez les réglages : **Réglages recommandés** (le mieux pour commencer), **Derniers réglages** ou **Ouvrir les réglages** pour activer ou désactiver certaines étapes et choisir les outils.
3. Pour la nébuleuse de la Rosette, vérifiez que l'étape **Look Hubble** utilise **Soft**.
4. Facultatif : **Conserver toutes les étapes intermédiaires**. Chaque étape est alors enregistrée comme instantané et l'image s'ouvre ensuite dans la fenêtre principale, pour pouvoir encore modifier certaines étapes.
5. Cliquez sur **Appliquer**. SmartAstro affiche la progression ainsi qu'une estimation du temps et de l'espace disque nécessaires.

### 3.3 Enregistrer et exporter

Une fois le flux automatique terminé, les résultats se trouvent dans le dossier **SmartAstro Ergebnisse** à côté de votre image : l'image terminée en **JPG, PNG, TIFF ou FITS**, si vous le souhaitez une image **avant/après** (l'empilement d'origine à côté du résultat) et une **image du flux de travail** qui montre chaque étape sous forme de petite vignette.

<p align="center"><img src="../img/quick/fr/rosette_window.jpg" width="520" alt="La nébuleuse de la Rosette terminée dans la fenêtre principale"> <img src="../img/quick/fr/export_dialog.png" width="330" alt="Fenêtre d'export"></p>

Si vous avez conservé les étapes intermédiaires, l'image est ouverte dans la fenêtre principale. Cliquez en haut à droite sur **Enregistrer le résultat** (Ctrl+E) :

<p align="center"><img src="../img/quick/fr/btn_save.png" height="34" alt="3.3 Enregistrer et exporter"></p>

- **Format** : JPG ou PNG pour partager, TIFF pour imprimer, FITS pour continuer dans d'autres programmes (avec coordonnées célestes, sans inscriptions).
- **Taille** : pleine résolution ou tailles courantes comme 4K, web et forums, Full HD ou Instagram.
- **Dans l'image** : noms des objets, grille, échelle, votre signature et un encadré d'informations peuvent être dessinés dans les fichiers JPG et PNG. Ils se règlent dans le menu **Sortie**.

<!-- pagebreak -->

## 4. Voie 2 : étape par étape

Si vous voulez voir et décider chaque étape vous-même, parcourez les phases à gauche. Inutile de comprendre chaque curseur : chaque étape s'ouvre avec les valeurs que SmartAstro recommande pour votre image.

### 4.1 Comment fonctionne une étape

<img src="../img/quick/fr/rosette_stretch.jpg" align="right" width="460" alt="4.1 Comment fonctionne une étape">

1. **Phases** (en haut à gauche) : Préparer, Calibrer, Clarifier, Étirer, Couleur, Affiner. Les petites constellations se remplissent d'étoiles au fur et à mesure des étapes terminées.
2. En dessous, les **étapes** de la phase choisie.
3. **Options** de l'étape : choisissez un outil et, si vous le souhaitez, déplacez les curseurs. Les outils en direct montrent chaque modification immédiatement dans l'image.
4. Cliquez sur **Appliquer**. L'étape est calculée et vous y restez pour comparer et ajuster. Le bouton **Étape suivante** est maintenant mis en évidence.
5. Si vous déplacez de nouveau un curseur, **Appliquer** est de nouveau mis en évidence. Quand le résultat vous plaît, cliquez sur **Étape suivante**.

Chaque résultat est conservé comme **instantané** dans la colonne de droite. Un clic sur un instantané réaffiche cet état ; **Ctrl+Z** annule la dernière étape.

### 4.2 La dernière étape : enregistrer le résultat

<img src="../img/quick/fr/rosette_done.jpg" align="right" width="380" alt="4.2 La dernière étape : enregistrer le résultat">

Après la dernière étape (**Remettre les étoiles**), SmartAstro vous indique que votre image est terminée :

- **Enregistrer le résultat …** ouvre la fenêtre d'export présentée en 3.3.
- **En tirer encore plus** : noms des objets, signature, encadré d'informations, image du flux de travail et image avant/après.
- **Retour à la dernière étape** si vous souhaitez modifier quelque chose.

Astuce : **Fichier › Enregistrer le projet** (Ctrl+S) conserve tous les instantanés, pour reprendre plus tard exactement là où vous vous êtes arrêté.

## 5. Bon à savoir

- **Info-bulles** : laissez la souris sur un bouton ou un curseur pour une courte explication. Elles se désactivent dans **Affichage**.
- La **comparaison A/B** (Ctrl+B) affiche un volet avant/après dans l'image ; **Vers la fenêtre de comparaison** (Ctrl+K) ouvre un état dans sa propre fenêtre.
- **Flux de travail** : votre propre ordre d'étapes, d'outils et de valeurs s'enregistre via **Flux de travail › Enregistrer le flux de travail**.
- Le manuel complet explique chaque menu, chaque étape et chaque curseur : voir le [manuel](../manual/MANUAL_fr.md).

<p align="center"><sub>SmartAstro est un logiciel gratuit. Les programmes tiers mentionnés (GraXpert, Cosmic Clarity, RC Astro, StarNet) appartiennent à leurs éditeurs.</sub></p>
