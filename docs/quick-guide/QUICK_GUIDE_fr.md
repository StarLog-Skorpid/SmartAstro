<p align="center"><img src="../img/logo.png" width="96" alt="SmartAstro"></p>

<h1 align="center">SmartAstro · Guide rapide</h1>

🌐 [English](README.md) · [Deutsch](QUICK_GUIDE_de.md) · [Español](QUICK_GUIDE_es.md) · [Français](QUICK_GUIDE_fr.md) · [简体中文](QUICK_GUIDE_zh.md) · [PDF](../pdf/SmartAstro_Quick_Guide_FR.pdf)

<p align="center"><b>De l'image empilée de votre télescope intelligent à l'astrophoto finie en quelques clics.</b><br><sub>SmartAstro 1.12.26p</sub></p>

---

## Sommaire

- [1. Avant de commencer](#1-avant-de-commencer)
  - [1.1 Télécharger et lancer](#11-télécharger-et-lancer)
  - [1.2 Programmes complémentaires](#12-programmes-complémentaires)
  - [1.3 Votre image](#13-votre-image)
- [2. La voie rapide : le flux automatique](#2-la-voie-rapide--le-flux-automatique)
- [3. La voie détaillée : étape par étape](#3-la-voie-détaillée--étape-par-étape)
  - [3.1 Les six phases](#31-les-six-phases)
  - [3.2 Le rendu Hubble](#32-le-rendu-hubble)
- [4. Enregistrer et partager](#4-enregistrer-et-partager)
- [5. Bon à savoir](#5-bon-à-savoir)

---

## 1. Avant de commencer

### 1.1 Télécharger et lancer

Téléchargez la dernière version de `SmartAstro.exe` sur la page **Releases** de GitHub, placez-la dans son propre dossier et lancez-la d'un double-clic. Il n'y a rien à installer. Au premier démarrage, vous choisissez votre langue.

> **Windows SmartScreen :** SmartAstro est gratuit et n'est pas signé avec un certificat payant. Windows peut donc afficher « Windows a protégé votre ordinateur » au premier démarrage. Cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.

### 1.2 Programmes complémentaires

<img src="../img/manual/fr/first_found.jpg" align="right" width="364" alt="Programmes complémentaires">

Au premier démarrage, SmartAstro cherche sur votre PC les programmes qu'il peut utiliser. Pour commencer, deux programmes gratuits suffisent :

- **GraXpert** réduit le bruit, améliore la netteté et retire les gradients.
- **StarNet** retire les étoiles pour que vous puissiez travailler la nébuleuse seule.

Cosmic Clarity, SyQon et RC Astro (payant) sont aussi pris en charge, mais pas nécessaires. Sous **Réglages › Programmes externes**, **Télécharger** mène à la page de l'éditeur. **Tester** vérifie avec une petite image que tout fonctionne.

<br clear="right">

### 1.3 Votre image

<img src="../img/manual/fr/filter_dialog.jpg" align="right" width="364" alt="Votre image">

L'idéal est l'image empilée linéaire, telle que votre télescope l'enregistre. Elle est encore très sombre. SmartAstro lit les formats FITS, XISF, TIFF, PNG et JPG. **Faites simplement glisser le fichier sur la fenêtre** ou utilisez **Fichier › Ouvrir image(s)**. Ouvrez ensemble les fichiers d'un même objet.

SmartAstro demande ensuite quel filtre a servi à la prise de vue. Le plus souvent, il est déjà indiqué dans le fichier et vous confirmez simplement avec **Oui, exact**.

<br clear="right">

## 2. La voie rapide : le flux automatique

Le flux automatique traite tout seul une image ou un dossier entier. Il mesure chaque image et choisit les valeurs adaptées.

1. Cliquez sur **Flux automatique** dans la barre de menus, en haut.
2. Choisissez vos images : **Choisir des fichiers**, **Choisir un dossier** ou **Image actuelle** pour l'image ouverte.
3. Laissez **Réglages recommandés** sélectionné et vérifiez le filtre dans la colonne de droite.
4. Pour modifier l'image plus tard, cochez **Conserver toutes les étapes intermédiaires**.
5. Cliquez sur **Lancer**. La durée approximative est indiquée au-dessus.

<p align="center"><img src="../img/manual/fr/auto_dialog.jpg" width="728" alt="La voie rapide : le flux automatique"><br><sub>Trois images à partir de cinq fichiers : SmartAstro reconnaît ce qui va ensemble.</sub></p>

Les images finies se trouvent dans le dossier **Résultats SmartAstro**, à côté de vos prises de vue. Pour les nébuleuses prises avec un filtre bi-bande, le rendu Hubble est déjà inclus.

## 3. La voie détaillée : étape par étape

Ici, c'est vous qui décidez. Chaque étape s'ouvre avec les valeurs que SmartAstro recommande pour votre image. Il n'est donc pas nécessaire de comprendre tous les curseurs.

<p align="center"><img src="../img/manual/fr/window_full.jpg" width="100%" alt="La voie détaillée : étape par étape"><br><sub>1 Menus · 2 Phases · 3 Étapes · 4 Options · 5 Image · 6 Instantanés · 7 Enregistrer le résultat</sub></p>

1. En haut à gauche, vous voyez les six **phases** et, en dessous, les **étapes** de la phase choisie.
2. Cliquez sur **Appliquer**. L'étape est calculée et vous voyez le résultat dans l'image.
3. Cela ne vous plaît pas ? Déplacez un curseur et cliquez de nouveau sur **Appliquer**. **↺ Auto** rétablit la valeur recommandée.
4. **Étape suivante →** permet d'avancer, **Passer** laisse une étape de côté.

Chaque étape calculée reste à droite sous forme d'**instantané**. Un double-clic vous y ramène, **Ctrl+Z** annule la dernière étape. Votre image d'origine n'est jamais modifiée.

### 3.1 Les six phases

| Phase | Ce qui se passe |
|---|---|
| **Préparer** | Couper les bords, trouver la position dans le ciel, retirer les pixels chauds, le gradient et la dominante de couleur du fond |
| **Calibrer** | Couleurs naturelles d'après les étoiles, retirer la dominante verte et, pour les galaxies, ajouter le Hα si vous le souhaitez |
| **Clarifier** | Accentuer, réduire le bruit et retirer les étoiles |
| **Étirer** | L'image sombre devient claire, puis les courbes affinent le contraste |
| **Couleur** | Rendu Hubble, décalage des couleurs et saturation |
| **Affiner** | Contraste local, retirer le voile, remettre les étoiles et lisser le dernier grain |

<p align="center"><img src="../img/manual/common/step_stretch_1.jpg" width="48%" alt="Les six phases"> <img src="../img/manual/common/step_stretch_2.jpg" width="48%" alt="Les six phases"><br><sub>Le moment le plus important : l'étirement révèle ce que contient l'image.</sub></p>

### 3.2 Le rendu Hubble

<img src="../img/manual/fr/opt_hubble.jpg" align="right" width="260" alt="Le rendu Hubble">

Pour les nébuleuses prises avec un filtre bi-bande ou à bande étroite, il y a l'étape **Hubble Studio**. Elle colore l'hydrogène et le soufre en doré et l'oxygène en bleu.

- Le plus simple : choisissez **Soft** et cliquez sur **Appliquer**.
- Avec plus de contrôle : **Ouvrir Hubble Studio** vous guide en cinq étapes à travers la palette, les couleurs et la structure.
- Pour les utilisateurs expérimentés : le mode **Expert** propose douze palettes et tous les réglages.

Pour les images couleur normales, cette étape est ignorée.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_hubble_1.jpg" width="48%" alt="Le rendu Hubble"> <img src="../img/manual/common/step_hubble_2.jpg" width="48%" alt="Le rendu Hubble"><br><sub>Avant et après avec la palette Soft</sub></p>

## 4. Enregistrer et partager

<img src="../img/manual/fr/export_dialog.jpg" align="right" width="458" alt="Enregistrer et partager">

Cliquez en haut à droite sur **Enregistrer le résultat** ou appuyez sur **Ctrl+E**.

- **JPG** pour partager, **PNG** ou **TIFF** pour l'impression et la retouche, **FITS** pour les autres logiciels d'astronomie.
- **Taille** : pleine résolution ou plus petit, par exemple pour les forums ou Instagram.
- **Dans l'image** : noms des objets, signature, encadré d'informations et plus.

<br clear="right">

<img src="../img/manual/fr/beforeafter_dialog.jpg" align="right" width="458" alt="Enregistrer et partager">

Le menu **Sortie** offre encore plus :

- **Avant/après** : l'image empilée et le résultat côte à côte.
- **Image du flux de travail** : toutes les étapes en mosaïque sur une seule image.
- **Processing Clip** : le chemin jusqu'à l'image finie en une courte vidéo.

<br clear="right">

## 5. Bon à savoir

- Continuer plus tard : **Fichier › Enregistrer le projet** (Ctrl+S) enregistre tous les instantanés.
- Comparer : **Comparaison A/B** (Ctrl+B) partage l'image en avant et après.
- Explications : laissez la souris immobile sur un bouton ou un curseur.
- Votre propre flux : **Flux de travail › Enregistrer le flux de travail** mémorise les étapes, les outils et les valeurs.
- Quelque chose ne marche pas ? **Réglages › Signaler un problème** crée un fichier que vous pouvez envoyer à l'adresse affichée.
- En savoir plus : le **point d'interrogation** en haut à droite ouvre le manuel complet et les tutoriels vidéo.

<p align="center"><img src="../img/manual/common/closing.jpg" width="100%" alt="IC 410"><br><sub>IC 410, traitée avec SmartAstro</sub></p>

---

📖 **[Chaque étape et chaque curseur en détail : le manuel complet](../manual/MANUAL_fr.md)**

