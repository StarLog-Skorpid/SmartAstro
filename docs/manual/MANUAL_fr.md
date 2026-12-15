<p align="center"><img src="../img/logo.png" width="96" alt="SmartAstro"></p>

<h1 align="center">SmartAstro · Manuel d’utilisation</h1>

<p align="center"><b>Tous les menus, toutes les phases, toutes les étapes et tous les curseurs de SmartAstro expliqués.</b><br><sub>SmartAstro 1.12.26a</sub></p>

🌐 [English](MANUAL_en.md) · [Deutsch](MANUAL_de.md) · [Español](MANUAL_es.md) · [Français](MANUAL_fr.md) · [简体中文](MANUAL_zh.md)

---

## Sommaire

- [1. La fenêtre du programme](#1-la-fenêtre-du-programme)
  - [1.1 Barre de titre](#11-barre-de-titre)
  - [1.2 Barre de menus](#12-barre-de-menus)
- [2. La fenêtre principale](#2-la-fenêtre-principale)
  - [2.1 Phases](#21-phases)
  - [2.2 Liste des étapes](#22-liste-des-étapes)
  - [2.3 Options](#23-options)
  - [2.4 Zone d’image et barres d’outils](#24-zone-dimage-et-barres-doutils)
  - [2.5 Barre des instantanés](#25-barre-des-instantanés)
- [3. Phases et étapes](#3-phases-et-étapes)
  - [3.1 Phase Préparer](#31-phase-préparer)
  - [3.2 Phase Calibrer](#32-phase-calibrer)
  - [3.3 Phase Clarifier](#33-phase-clarifier)
  - [3.4 Phase Étirer](#34-phase-étirer)
  - [3.5 Phase Couleur](#35-phase-couleur)
  - [3.6 Phase Affiner](#36-phase-affiner)
- [4. Workflow automatique](#4-workflow-automatique)
- [5. Menu Sortie](#5-menu-sortie)
  - [5.1 Exporter](#51-exporter)
  - [5.2 Noms des objets](#52-noms-des-objets)
  - [5.3 Signature](#53-signature)
  - [5.4 Encadré d’informations](#54-encadré-dinformations)
  - [5.5 Image du workflow](#55-image-du-workflow)
  - [5.6 Avant/après](#56-avantaprès)
- [6. Instantanés](#6-instantanés)
- [7. Raccourcis clavier](#7-raccourcis-clavier)

---


## 1. La fenêtre du programme

La fenêtre de SmartAstro comporte quatre zones : en haut la barre de titre avec les menus, à gauche la colonne des phases, étapes et options, au centre l’image et à droite les instantanés.

<p align="center"><img src="../img/fr/window_full.jpg" alt="La fenêtre du programme"></p>


### 1.1 Barre de titre

<p align="center"><img src="../img/fr/titlebar.png" alt="Barre de titre"></p>

- **Maison** : choisir le dossier de travail où SmartAstro range images et données de projet.
- **Feuille** : nouveau départ avec une fenêtre vide (comme Fichier › Nouveau).
- **Disquette** : enregistrer le projet avec tous les instantanés.
- **Dossier** : ouvrir un projet enregistré.
- **?** : à propos de SmartAstro, version et licences.
- **Tasse** : soutenir le développement gratuit de SmartAstro.
- À droite : le nom du projet ouvert et les boutons habituels de la fenêtre.


### 1.2 Barre de menus

Chaque menu est montré ouvert ci-dessous, suivi de ce que font ses entrées.


#### 1.2.1 Fichier

<p align="center"><img src="../img/fr/menu_0.png" width="520" alt="Fichier"></p>

| Entrée | Fonction |
|---|---|
| **Nouveau** | Fenêtre vide, comme après un redémarrage. |
| **Ouvrir image(s)** | Ouvre une image, ou deux à trois images à filtre unique à la fois. |
| **Enregistrer le projet** | Enregistre tous les instantanés comme projet. |
| **Ouvrir un projet** | Ouvre un projet enregistré et reprend là où vous vous êtes arrêté. |
| **Afficher l'en-tête FITS** | Affiche l’en-tête FITS (données de prise de vue). |
| **Libérer de l'espace** | Trouve les anciens fichiers de projet et les met à la corbeille. |
| **Quitter** | Ferme SmartAstro (demande d’abord si quelque chose n’est pas enregistré). |


#### 1.2.2 Sortie

<p align="center"><img src="../img/fr/menu_1.png" width="520" alt="Sortie"></p>

| Entrée | Fonction |
|---|---|
| **Exporter** | Enregistre l’image actuelle en JPG, PNG, TIFF ou FITS. |
| **Noms des objets** | Noms des nébuleuses, galaxies et amas. |
| **Signature** | Votre nom ou logo dans l’image. |
| **Encadré d'informations** | Encadré avec les données de l’image. |
| **Image du flux de travail** | Toutes les étapes en vignettes dans une image. |
| **Avant/après** | Empilement d’origine et résultat côte à côte. |


#### 1.2.3 Affichage

<p align="center"><img src="../img/fr/menu_2.png" width="520" alt="Affichage"></p>

| Entrée | Fonction |
|---|---|
| **Vers la fenêtre de comparaison** | Ouvre l’état affiché dans sa propre fenêtre. |
| **Comparaison A/B** | Volet entre l’état A/B et l’état actuel. |
| **Ajuster** | Image entière dans la fenêtre. |
| **100 %** | Un pixel d’écran par pixel d’image. |
| **Activer/désactiver les info-bulles** | Active ou désactive les courtes explications sous la souris. |


#### 1.2.4 Flux de travail

<p align="center"><img src="../img/fr/menu_3.png" width="520" alt="Flux de travail"></p>

| Entrée | Fonction |
|---|---|
| **Annuler la dernière étape** | Supprime la dernière étape calculée. |
| **Enregistrer le flux de travail** | Enregistre l’ordre, les outils et les valeurs des étapes. |
| **Charger un flux de travail** | Charge un workflow enregistré. |
| **Gérer les flux de travail** | Supprimer un workflow ou le marquer comme favori (chargé à chaque démarrage). |
| **Revenir au standard** | Retour au workflow standard. |


#### 1.2.5 Flux automatique

**✦ Workflow automatique** est un bouton directement dans la barre de menus. Il ouvre la fenêtre du workflow automatique (chapitre 4).


#### 1.2.6 Réglages

<p align="center"><img src="../img/fr/menu_5.png" width="520" alt="Réglages"></p>

<p align="center"><img src="../img/fr/menu_5_sub.png" width="560" alt="Langue"></p>

| Entrée | Fonction |
|---|---|
| **Programmes externes** | Chemins de GraXpert, Cosmic Clarity, RC Astro et StarNet, avec test. |
| **Catalogue d’étoiles (hors ligne)** | Catalogue d’étoiles Gaia local facultatif : télécharger (env. 1,1 Go), état, supprimer. Rend « Trouver la position » plus rapide et utilisable hors ligne. |
| **Langue** | Langue du programme (après redémarrage). |
| **Rechercher des mises à jour** | Cherche une version plus récente sur GitHub. |


## 2. La fenêtre principale


### 2.1 Phases

<p align="center"><img src="../img/fr/phases.png" width="340" alt="Phases"></p>

Les six cartes en haut à gauche sont les phases du traitement. Chacune montre une petite constellation qui gagne des étoiles à chaque étape terminée, ainsi que le nombre d’étapes terminées. Un clic sur une carte affiche ses étapes. La ligne colorée suit un ciel nocturne du crépuscule à l’aube : elle montre où vous en êtes dans l’ensemble du traitement.


### 2.2 Liste des étapes

<p align="center"><img src="../img/fr/steplist.png" width="340" alt="Liste des étapes"></p>

Les étapes de la phase choisie. Étoile pleine = terminée, étoile vide = ouverte, grisée = ignorée. Les étapes se déplacent par glisser-déposer à l’intérieur de leur phase. **+ Insérer une fonction** ajoute une étape (même une déjà présente, par exemple une seconde réduction du bruit).


### 2.3 Options

<p align="center"><img src="../img/fr/options.png" width="340" alt="Options"></p>

- **Outil** : les méthodes disponibles pour l’étape. **Tout comparer** en calcule plusieurs et les montre côte à côte.
- **Curseurs** : chaque curseur démarre avec la valeur mesurée sur votre image. **↺ Auto** à côté d’un curseur le remet à cette valeur ; **Valeurs recommandées** les remet tous.
- **Aperçu en direct** : les outils en direct montrent chaque changement immédiatement. Il n’est appliqué qu’avec **Exécuter**.
- **SmartMask** : limite l’étape à la nébuleuse ou à la galaxie. **Force du masque** 1 = au plus près de l’objet, 0 = toute l’image. **Afficher le masque** montre la zone.
- **Exécuter** calcule l’étape. Vous restez dans l’étape et **Étape suivante** est mise en évidence. Si vous modifiez une valeur, **Exécuter** est de nouveau mis en évidence.
- **Ignorer** saute l’étape, **↺** (réinitialiser) l’annule. **← Étape précédente** et **Étape suivante →** changent d’étape sans rien calculer.
- Les outils qui ont besoin d’un programme externe affichent **⚙ Configurer le chemin …** tant qu’il n’est pas configuré.


### 2.4 Zone d’image et barres d’outils

<p align="center"><img src="../img/fr/toolbars.png" alt="Zone d’image et barres d’outils"></p>

- **Ajuster** montre toute l’image, **100 %** un pixel d’écran par pixel d’image. La molette zoome, glisser déplace l’image.
- **Comparaison A/B** (Ctrl+B) pose un volet sur l’image : à gauche l’état marqué pour A/B, à droite l’état actuel.
- **Vers la fenêtre de comparaison** (Ctrl+K) ouvre l’état actuel dans sa propre fenêtre. **Lié** : zoom et déplacement agissent de la même façon dans toutes les fenêtres.
- **Enregistrer le résultat** (Ctrl+E) ouvre l’export (chapitre 5.1).
- Ligne **Image** : **Info** (objet, champ, exposition, appareil), **Grille** (coordonnées célestes), **Objets** (noms des nébuleuses, galaxies et amas), **Échelle** (échelle et boussole). La position dans le ciel est trouvée automatiquement si nécessaire.
- À droite de la ligne : taille de l’image et si elle est encore linéaire ou déjà étirée. La barre d’état en bas montre le fichier.

<p align="center"><img src="../img/fr/ab_compare.jpg" width="420" alt="Comparaison A/B : volet entre deux états"> <img src="../img/fr/layers_on.jpg" width="420" alt="Encadré d’informations et noms d’objets sur l’image"><br><sub>Comparaison A/B : volet entre deux états  ·  Encadré d’informations et noms d’objets sur l’image</sub></p>


### 2.5 Barre des instantanés

Chaque étape calculée est conservée comme instantané avec une petite image, l’outil et les valeurs utilisées. Le chapitre 6 explique tout à ce sujet.

<!-- pagebreak -->

## 3. Phases et étapes

Ce chapitre passe en revue chaque étape dans l’ordre du workflow standard. Chaque étape montre deux exemples réels côte à côte : à gauche la **galaxie Waterbug (NGC 5033)**, une image couleur à large bande, à droite **NGC 7000** avec un filtre bi-bande, finie avec le look Hubble **Soft**. Chaque moitié montre la colonne gauche de la fenêtre avec les options utilisées et le résultat dans l’image.


### 3.1 Phase Préparer

*linéaire · nettoyer*


#### 3.1.1 Recadrer

Coupe les bords irréguliers laissés par l'empilement. De préférence en première étape, pour que les bords ne gênent pas les étapes suivantes.  
*Terme technique: SmartCrop*

**Commandes:**

- **Angle**
- **Retirer les bords vides**
- **Afficher le bruit**

<p align="center"><img src="../img/fr/step_crop.jpg" alt="Exemple · Recadrer"></p>


#### 3.1.2 Trouver la position

Détermine quelle partie du ciel figure sur l'image en comparant les étoiles au catalogue Gaia. La calibration des couleurs, les noms des objets et l'encadré d'informations en ont besoin. Internet n'est nécessaire que la première fois pour cette partie du ciel.  
*Terme technique: Plate solving*

**Catalogue d’étoiles hors ligne (facultatif)**

<img src="../img/fr/catalog_dialog.png" align="right" width="400" alt="Réglages › Catalogue d’étoiles (hors ligne)">

Sans autre téléchargement, **Trouver la position** demande à des serveurs en ligne les étoiles de chaque nouvelle zone du ciel. En option, un catalogue d’étoiles Gaia DR3 local peut être téléchargé une fois : **Trouver la position** est alors plus rapide et fonctionne sans internet. Dans les options de l’étape, la zone **Catalogue d’étoiles** indique s’il est installé ; sinon, **Télécharger le catalogue Gaia** lance le téléchargement. La même chose se trouve dans **Réglages › Catalogue d’étoiles (hors ligne)**, avec en plus **Supprimer**.

- Téléchargement : env. 1,1 Go, env. 1,5 Go une fois décompressé, rangé dans le dossier de SmartAstro sous `catalog\gaia`.
- La progression affiche les mégaoctets, la vitesse et le temps restant. **Annuler** arrête le téléchargement ; le relancer reprend là où il s’est arrêté. Le téléchargement tourne en arrière-plan, vous pouvez continuer à travailler.
- Données : Gaia DR3 (ESA/Gaia/DPAC), Siril Astrometry Catalogue, licence CC BY 4.0.

<p align="center"><img src="../img/fr/step_solve.jpg" alt="Exemple · Trouver la position"></p>


#### 3.1.3 Retirer les pixels chauds

Trouve des pixels isolés trop clairs (chauds, rouges) ou trop sombres (froids, bleus) et les remplace par leur entourage. Les valeurs viennent de votre image ; les cœurs des étoiles sont protégés.  
*Terme technique: Cosmetic Correction*

**Commandes:**

- **Pixels chauds**
- **Pixels froids**
- **Afficher dans l'image**

<p align="center"><img src="../img/fr/step_cosmetic.jpg" alt="Exemple · Retirer les pixels chauds"></p>


#### 3.1.4 Retirer le gradient

Retire la pollution lumineuse et la luminosité inégale du fond, pour que le ciel soit partout aussi sombre.  
*Terme technique: Background Extraction*

**Outils:** **SmartGradient** · **GraXpert** ¹ · **Comparer les deux**

**Commandes:**

- **Force**

<p align="center"><img src="../img/fr/step_gradient.jpg" alt="Exemple · Retirer le gradient"></p>


#### 3.1.5 Neutraliser le fond

Rend le fond de ciel gris neutre. Automatique : SmartAstro trouve lui-même les zones de ciel les plus sombres et sans étoiles (aucun rectangle nécessaire) et y égalise les trois canaux de couleur par un décalage. Force 100 % = totalement neutre ; moins garde un peu de la teinte d'origine du ciel.  
*Terme technique: Background Neutralization*

**Outils:** **Automatique**

**Commandes:**

- **Force**

<p align="center"><img src="../img/fr/step_bgneutral.jpg" alt="Exemple · Neutraliser le fond"></p>


### 3.2 Phase Calibrer

*linéaire · couleur*


#### 3.2.1 Calibration des couleurs

Donne des couleurs fidèles : la luminosité de chaque étoile en rouge, vert et bleu est comparée à son spectre mesuré par Gaia, selon la caméra et le filtre. Ensuite, une étoile semblable au Soleil est blanche et le ciel gris neutre.  
*Terme technique: SPCC*

**Commandes:**

- **Bande passante Hα / SII (nm)**
- **Bande passante OIII (nm)**

<p align="center"><img src="../img/fr/step_spcc.jpg" alt="Exemple · Calibration des couleurs"></p>


#### 3.2.2 Retirer la dominante verte

Retire une dominante verte. La force est mesurée sur l'image ; en général bien moins que 1 suffit, sinon le ciel devient rougeâtre.  
*Terme technique: SCNR*

**Commandes:**

- **Force**

<p align="center"><img src="../img/fr/step_scnr.jpg" alt="Exemple · Retirer la dominante verte"></p>


### 3.3 Phase Clarifier

*linéaire · netteté, bruit, étoiles*


#### 3.3.1 Accentuer

Rend les détails flous à cause de l'air et de l'optique. Fonctionne le mieux tant que l'image est encore linéaire.  
*Terme technique: Deconvolution*

**Outils:** **BlurXTerminator** ¹ · **GraXpert** ¹ · **Cosmic Clarity** ¹ · **Manuel** · **Tout comparer**

**Commandes:**

- **Force**

<p align="center"><img src="../img/fr/step_sharpen.jpg" alt="Exemple · Accentuer"></p>


#### 3.3.2 Réduire le bruit

Lisse le bruit granuleux, surtout dans le fond sombre. Trop rend l'image cireuse.  
*Terme technique: Noise Reduction*

**Outils:** **NoiseXTerminator** ¹ · **GraXpert** ¹ · **Cosmic Clarity** ¹ · **Manuel** · **Tout comparer**

**Commandes:**

- **Force**
- **Couleur**

<p align="center"><img src="../img/fr/step_denoise.jpg" alt="Exemple · Réduire le bruit"></p>


#### 3.3.3 Retirer les étoiles

Sépare les étoiles de la nébuleuse. La nébuleuse peut alors être travaillée plus fortement ; les étoiles reviennent à la fin.  
*Terme technique: Star Removal*

**Outils:** **StarXTerminator** ¹ · **StarNet** ¹ · **Tout comparer**

<p align="center"><img src="../img/fr/step_starless.jpg" alt="Exemple · Retirer les étoiles"></p>


### 3.4 Phase Étirer

*tons*


#### 3.4.1 Étirer

Rend visible l'image brute presque noire en éclaircissant ses parties sombres. L'étape la plus importante.  
*Terme technique: Stretch*

**Outils:** **SmartStretch** · **Étirement équilibré** · **Étirement hybride** · **Étirement des tons moyens** · **Tout comparer**

**Commandes:**

- **Force**: Étire toute l'image davantage (droite) ou moins (gauche). 0 = mesuré sur l'image.
- **Luminosité du fond**: Luminosité du ciel vide dans l'image finale. La bande montre le vrai ciel de votre image à chaque position du curseur. S’applique à tous les étirements à la fois, aussi à « Tout comparer ». « Valeurs recommandées » rend à chacun sa propre valeur.
- **Écrêtage des ombres**: Tout ce qui est plus sombre que cette limite devient noir. Plus à droite : plus de contraste, mais les nébuleuses faibles peuvent se perdre.
- **Montrer la nébuleuse faible**: Fait ressortir la nébuleuse qui se distingue à peine du ciel, sans renforcer le grain. Avec des objets bien visibles, le curseur reste à 0.
- **Aperçu en direct**: Montre immédiatement chaque changement dans l'image. Il n'est appliqué qu'avec « Appliquer ».
- **Luminosité de l'objet**
- **Structure**: À droite : plus de contraste là où l'objet a vraiment de la structure. À gauche : plus uniforme.
- **Luminosité des cœurs**: Luminosité des parties les plus claires de l'objet. À gauche, plus de détails sont gardés au centre.
- **Couleur dans l'objet**: À droite plus intense, à gauche plus calme. Le réglage automatique évite une image criarde.
- **Extensions faibles**: Les parties très faibles reliées à l'objet (queues de marée, bras extérieurs, panache ténu) sont légèrement rehaussées comme une lueur douce. Le ciel vide reste tel quel. 0 = désactivé.
- **Fond laiteux**: Pose les structures de SmartStretch sur le fond doux et laiteux de l'étirement Hybrid. Seule la luminosité à grande échelle vient de Hybrid ; les structures fines, les couleurs et le grain restent ceux de SmartStretch. 0 = désactivé, 1 = fond entièrement comme Hybrid.
- **Masque plus petit / plus grand**
- **Afficher le masque sur l'image**

<p align="center"><img src="../img/fr/step_stretch.jpg" alt="Exemple · Étirer"></p>


#### 3.4.2 Courbes

Éclaircit la nébuleuse ou la galaxie, ou assombrit un peu le ciel. La courbe commence neutre et ne change rien. Cinq points se placent aux endroits caractéristiques de votre image : ciel, structures fines, objet, structures claires et cœurs.  
*Terme technique: Curves*

**Commandes:**

- **Ciel**
- **Structures fines**
- **Objet**
- **Structures claires**
- **Cœurs**
- **Force du masque**
- **Aperçu en direct**: Montre immédiatement chaque changement dans l'image. Il n'est appliqué qu'avec « Appliquer ».
- **Utiliser SmartMask**
- **Afficher le masque sur l'image**

<p align="center"><img src="../img/fr/step_curves.jpg" alt="Exemple · Courbes"></p>


### 3.5 Phase Couleur

*étirée · façonner les couleurs*


#### 3.5.1 Look Hubble

L'hydrogène devient doré, l'oxygène bleu, comme sur les célèbres images de Hubble. SmartAstro cherche en arrière-plan le réglage le plus proche des couleurs typiques de Hubble ; vous ne choisissez que la variante. Conçu pour les images bi-bande et à bande étroite. Pour plus de palettes et plus de réglages des couleurs, utilisez le programme QHC - Quick Hubble Creator.  
*Terme technique: Hubble Palette*

**Outils:** **Soft**: Or et bleu doux · **SHO**: Look Hubble classique : or et bleu · **HSO**: Comme SHO, mais plus chaud · **Dynamique**: Doux, de l'orange au bleu-vert · **Naturel**: Hydrogène rouge, oxygène bleu · **Tout comparer**: Les cinq côte à côte

**Commandes:**

- **Part de bleu (oxygène)**: À droite : une plus grande partie de la nébuleuse devient bleue, à gauche : plus d'or
- **Part de rouge (soufre)**: À droite : une plus grande partie de la nébuleuse devient rouge rouille, à gauche : plus d'or
- **Intensité des couleurs**
- **Force du look**
- **Couleur cible or**: Teinte de l'hydrogène et du soufre : à gauche plus rouge, à droite plus jaune
- **Couleur cible parties sombres**: Teinte des parties sombres et faibles de l'or : à gauche rouge rouille, à droite orange
- **Couleur cible bleu**: Teinte de l'oxygène : à gauche bleu-vert, à droite bleu profond
- **Force du masque**
- **Aperçu en direct**: Montre immédiatement chaque changement dans l'image. Il n'est appliqué qu'avec « Appliquer ».
- **Utiliser SmartMask**
- **Afficher le masque sur l'image**

> La galaxie Waterbug est une image à large bande : le look Hubble y est ignoré et n’agit que sur l’image bi-bande.

<p align="center"><img src="../img/fr/step_hubble.jpg" alt="Exemple · Look Hubble"></p>


#### 3.5.2 Décaler les couleurs

Fait tourner certaines couleurs vers leurs voisines sans changer la luminosité. Cela se fait automatiquement seulement après le look Hubble. Les images aux couleurs naturelles restent inchangées.  
*Terme technique: Selective Color*

**Outils:** **Décaler les couleurs**

**Commandes:**

- **Rouge**
- **Jaune**
- **Vert**
- **Cyan**
- **Bleu**
- **Magenta**
- **Force du masque**
- **Aperçu en direct**: Montre immédiatement chaque changement dans l'image. Il n'est appliqué qu'avec « Appliquer ».
- **Utiliser SmartMask**
- **Afficher le masque sur l'image**

<p align="center"><img src="../img/fr/step_colorshift.jpg" alt="Exemple · Décaler les couleurs"></p>


#### 3.5.3 Saturation

Rend les couleurs plus intenses ou plus calmes, toutes ensemble ou chaque couleur séparément.  
*Terme technique: Saturation*

**Commandes:**

- **Toutes les couleurs**: 1 = inchangé
- **Rouge**
- **Jaune**
- **Vert**
- **Cyan**
- **Bleu**
- **Magenta**
- **Force du masque**
- **Aperçu en direct**: Montre immédiatement chaque changement dans l'image. Il n'est appliqué qu'avec « Appliquer ».
- **Utiliser SmartMask**
- **Afficher le masque sur l'image**

<p align="center"><img src="../img/fr/step_saturation.jpg" alt="Exemple · Saturation"></p>


### 3.6 Phase Affiner

*étirée · étoiles remises à la fin*


#### 3.6.1 Contraste local

Fait mieux ressortir les structures de la nébuleuse, sans augmenter le bruit du fond.  
*Terme technique: Local Contrast*

**Outils:** **Contraste local**

**Commandes:**

- **Force**
- **Taille des structures**: À gauche filaments fins, à droite grandes formes
- **Force du masque**
- **Aperçu en direct**: Montre immédiatement chaque changement dans l'image. Il n'est appliqué qu'avec « Appliquer ».
- **Utiliser SmartMask**
- **Afficher le masque sur l'image**

<p align="center"><img src="../img/fr/step_localcontrast.jpg" alt="Exemple · Contraste local"></p>


#### 3.6.2 Retirer le voile

Retire un voile laiteux de la nébuleuse et donne plus de profondeur.  
*Terme technique: Veil*

**Commandes:**

- **Force**
- **Force du masque**
- **Aperçu en direct**: Montre immédiatement chaque changement dans l'image. Il n'est appliqué qu'avec « Appliquer ».
- **Utiliser SmartMask**
- **Afficher le masque sur l'image**

<p align="center"><img src="../img/fr/step_veil.jpg" alt="Exemple · Retirer le voile"></p>


#### 3.6.3 Transparence de la nébuleuse

Rend les nébuleuses denses plus transparentes, pour mieux voir les couches à l'intérieur.  
*Terme technique: Nebula Transparency*

**Commandes:**

- **Force**
- **Force du masque**
- **Aperçu en direct**: Montre immédiatement chaque changement dans l'image. Il n'est appliqué qu'avec « Appliquer ».
- **Utiliser SmartMask**
- **Afficher le masque sur l'image**

<p align="center"><img src="../img/fr/step_transparency.jpg" alt="Exemple · Transparence de la nébuleuse"></p>


#### 3.6.4 Réduction fine du bruit

Lisse le grain restant dans l'image étirée. Quatre modèles d'IA basés sur SCUNet travaillent ensemble, 0,25 est la force habituelle. Le calcul prend une à trois minutes selon l'image ; ensuite, toute autre force est disponible immédiatement.  
*Terme technique: SCUNet*

**Outils:** **SCUNet Unified Smoothing**: Quatre modèles d'IA en un

**Commandes:**

- **Force**

<p align="center"><img src="../img/fr/step_finedn.jpg" alt="Exemple · Réduction fine du bruit"></p>


#### 3.6.5 Remettre les étoiles

Remet les étoiles dans l'image. Vous choisissez leur taille, leur luminosité et leur couleur.  
*Terme technique: Réintégrer les étoiles*

**Outils:** **Remettre les étoiles**

**Commandes:**

- **Taille des étoiles**: Plus petit : étoiles fines et discrètes, la nébuleuse ressort. Plus grand : les étoiles faibles deviennent aussi visibles.
- **Luminosité des étoiles**
- **Étoiles rouges**: Intensité de couleur des étoiles rougeâtres et froides. 1 = couleur de la calibration, à gauche plus pâle, à droite plus intense.
- **Étoiles jaunes**: Intensité de couleur des étoiles jaunâtres, semblables à notre Soleil. 1 = couleur de la calibration, à gauche plus pâle, à droite plus intense.
- **Étoiles bleues**: Intensité de couleur des étoiles bleutées et chaudes. 1 = couleur de la calibration, à gauche plus pâle, à droite plus intense.
- **Aperçu en direct**: Montre immédiatement chaque changement dans l'image. Il n'est appliqué qu'avec « Appliquer ».

<p align="center"><img src="../img/fr/step_stars.jpg" alt="Exemple · Remettre les étoiles"></p>

¹ GraXpert, Cosmic Clarity, RC Astro, StarNet: Programmes externes

<!-- pagebreak -->

## 4. Workflow automatique

<p align="center"><img src="../img/fr/auto_dialog.png" alt="Workflow automatique"></p>

Le workflow automatique traite une image ou tous les fichiers FITS d’un dossier avec toutes les étapes, toujours avec les valeurs que SmartAstro mesure sur chaque image. Il utilise exactement les mêmes fonctions que **Exécuter** dans la fenêtre principale.

- **Choisir des fichiers …** / **Choisir un dossier …** : les images. Les fichiers d’un même objet avec des filtres différents (par exemple Ha, OIII, SII) forment une seule image ; le filtre de chaque fichier peut être vérifié et modifié dans la liste.
- **Réglages recommandés**, **Derniers réglages** ou **Ouvrir les réglages** : dans la liste, chaque étape peut être activée ou désactivée, un outil choisi et des valeurs propres définies (colonne de droite).
- **Sortie** : type de fichier, taille et qualité comme à l’export, annotations dans l’image, en plus un fichier FITS, l’image du workflow et l’image avant/après.
- **Garder toutes les étapes intermédiaires** : chaque image est enregistrée comme projet avec tous les instantanés. Avec une seule image, elle s’ouvre ensuite dans la fenêtre principale.
- Avant le départ, SmartAstro estime la durée et l’espace disque. Les résultats sont enregistrés dans le dossier *SmartAstro Ergebnisse* à côté des images.


## 5. Menu Sortie

<img src="../img/fr/menu_1.png" align="right" width="460" alt="Menu Sortie">

Le menu **Sortie** réunit tout ce qui fait de l’image finie une image à partager. Les réglages sont conservés et servent aussi au workflow automatique.


### 5.1 Exporter

<p align="center"><img src="../img/fr/export_dialog.png" width="420" alt="Exporter"> <img src="../img/examples/result.jpg" width="300" alt="Exemple : image finie de NGC 7000"><br><sub>Exemple : image finie de NGC 7000</sub></p>

- **Format** : JPG, PNG, TIFF ou FITS. Le FITS garde les coordonnées célestes et ne contient jamais d’annotations.
- **Taille** : pleine résolution ou une taille courante (écran 4K, web et forums, Full HD, Instagram et messageries). La taille de fichier attendue est affichée.
- **Qualité** pour le JPG.
- **Dans l’image** : noms d’objets, grille, échelle, signature et encadré d’informations sont dessinés dans les fichiers JPG et PNG.


### 5.2 Noms des objets

<p align="center"><img src="../img/fr/deco_objects.png" width="300" alt="Noms des objets"> <img src="../img/fr/deco_sign.png" width="300" alt="Signature"> <img src="../img/fr/deco_info.png" width="300" alt="Encadré d’informations"><br><sub>Noms des objets  ·  Signature  ·  Encadré d’informations</sub></p>

Nomme les nébuleuses, galaxies et amas d’étoiles dans l’image. **Style** (minimal, classique, carte du ciel avec couleurs par type), **Au maximum**, **Taille du texte**, **Noms usuels** et **Couleur**.


### 5.3 Signature

Votre nom ou un logo dans l’image : **Texte**, **Logo**, **Police**, **Position**, **Taille du texte**, **Opacité** et **Couleur**.


### 5.4 Encadré d’informations

Un petit encadré avec les données de l’image : nom, numéros de catalogue, type, distance, luminosité et taille, appareil et exposition. Chaque ligne peut être activée ou désactivée.


### 5.5 Image du workflow

Une image qui montre chaque étape en vignette, de l’empilement brut au résultat, avec titre, deuxième ligne et auteur. Vous choisissez les étapes affichées et si le résultat apparaît en grand en dessous.

<p align="center"><img src="../img/fr/poster_dialog.png" width="420" alt="Image du workflow"> <img src="../img/examples/workflow.jpg" width="420" alt="Exemple : image du workflow"><br><sub>Exemple : image du workflow</sub></p>


### 5.6 Avant/après

À gauche l’empilement d’origine, à droite le résultat, sur la même portion du ciel. Formats 16:9, 1:1 ou image entière ; les petits objets sont agrandis.

<p align="center"><img src="../img/fr/beforeafter_dialog.jpg" width="420" alt="Avant/après"> <img src="../img/examples/beforeafter.jpg" width="420" alt="Exemple : image avant/après"><br><sub>Exemple : image avant/après</sub></p>


## 6. Instantanés

<p align="center"><img src="../img/fr/snapbar.png" width="200" alt="Instantanés"></p>

- Chaque **Exécuter** ajoute un instantané dans la colonne de droite : image, étape, outil et valeurs.
- **Clic** sur un instantané : affiche cet état et ouvre son étape avec les valeurs utilisées alors. Vous pouvez modifier les valeurs et recalculer ; les états suivants restent jusqu’à ce que vous exécutiez à nouveau une étape (ils apparaissent plus pâles).
- **Double-clic** ou **Revenir à cet état** (menu du clic droit) : continuer à partir de cet état.
- **Utiliser pour la comparaison A/B** (clic droit, symbole étoile) : cet instantané est le côté gauche du volet A/B (Ctrl+B).
- **Vers la fenêtre de comparaison** (clic droit ou Ctrl+K) : ouvre l’instantané dans sa propre fenêtre pour comparer plusieurs états côte à côte.
- **Ctrl+Z** (Workflow › Annuler la dernière étape) supprime la dernière étape ; **↺** dans les options annule l’étape affichée.
- **Fichier › Enregistrer le projet** garde tous les instantanés sur le disque ; **Fichier › Ouvrir un projet** reprend plus tard exactement là. **Fichier › Nettoyer le stockage** déplace les anciens fichiers de projet dans la corbeille.

<p align="center"><img src="../img/fr/compare_window.png" width="620" alt="Fenêtre de comparaison"></p>


## 7. Raccourcis clavier

| Touches | Action |
|---|---|
| `Ctrl+N` | Nouveau |
| `Ctrl+O` | Ouvrir image(s) |
| `Ctrl+S` | Enregistrer le projet |
| `Ctrl+L` | Ouvrir un projet |
| `Ctrl+Q` | Quitter |
| `Ctrl+E` | Exporter |
| `Ctrl+K` | Vers la fenêtre de comparaison |
| `Ctrl+B` | Comparaison A/B |
| `Ctrl+0` | Ajuster |
| `Ctrl+1` | 100 % |
| `Ctrl+Z` | Annuler la dernière étape |

