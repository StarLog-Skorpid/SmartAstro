<p align="center"><img src="../img/logo.png" width="96" alt="SmartAstro"></p>

<h1 align="center">SmartAstro · Manuel d'utilisation</h1>

🌐 [English](MANUAL_en.md) · [Deutsch](MANUAL_de.md) · [Español](MANUAL_es.md) · [Français](MANUAL_fr.md) · [简体中文](MANUAL_zh.md) · [PDF](../pdf/SmartAstro_Manual_FR.pdf)

<p align="center"><b>Du premier démarrage à l'image finie : tous les menus, toutes les étapes, Hubble Studio et son mode Expert, le flux automatique et toutes les sorties.</b><br><sub>SmartAstro 1.12.26p</sub></p>

---

## Sommaire

- [1. Premiers pas](#1-premiers-pas)
  - [1.1 Ce qu'il vous faut](#11-ce-quil-vous-faut)
  - [1.2 Quelles images vous pouvez ouvrir](#12-quelles-images-vous-pouvez-ouvrir)
  - [1.3 Votre première image en sept étapes](#13-votre-première-image-en-sept-étapes)
- [2. La fenêtre du programme](#2-la-fenêtre-du-programme)
  - [2.1 Vue d'ensemble](#21-vue-densemble)
  - [2.2 Barre de titre](#22-barre-de-titre)
  - [2.3 Phases et étapes](#23-phases-et-étapes)
  - [2.4 Options](#24-options)
  - [2.5 Image et barres d'outils](#25-image-et-barres-doutils)
  - [2.6 Instantanés](#26-instantanés)
  - [2.7 Comparer](#27-comparer)
- [3. Les menus](#3-les-menus)
  - [3.1 Fichier](#31-fichier)
  - [3.2 Sortie](#32-sortie)
  - [3.3 Affichage](#33-affichage)
  - [3.4 Flux de travail](#34-flux-de-travail)
  - [3.5 Fondu, flux automatique et YouTube](#35-fondu-flux-automatique-et-youtube)
  - [3.6 Réglages](#36-réglages)
- [4. Phases et étapes](#4-phases-et-étapes)
  - [4.1 Phase Préparer](#41-phase-préparer)
  - [4.2 Phase Calibrer](#42-phase-calibrer)
  - [4.3 Phase Clarifier](#43-phase-clarifier)
  - [4.4 Phase Étirer](#44-phase-étirer)
  - [4.5 Phase Couleur](#45-phase-couleur)
  - [4.6 Phase Affiner](#46-phase-affiner)
- [5. Hubble Studio](#5-hubble-studio)
  - [5.1 Trois chemins vers le rendu Hubble](#51-trois-chemins-vers-le-rendu-hubble)
  - [5.2 Mode Simple](#52-mode-simple)
  - [5.3 Les trois contrôles](#53-les-trois-contrôles)
  - [5.4 Mode Expert](#54-mode-expert)
  - [5.5 Les douze palettes](#55-les-douze-palettes)
  - [5.6 Bon à savoir](#56-bon-à-savoir)
- [6. Le flux automatique](#6-le-flux-automatique)
  - [6.1 Choisir les images](#61-choisir-les-images)
  - [6.2 Régler les étapes](#62-régler-les-étapes)
  - [6.3 Choisir la sortie](#63-choisir-la-sortie)
  - [6.4 Pendant le travail](#64-pendant-le-travail)
  - [6.5 Vos propres flux et le favori](#65-vos-propres-flux-et-le-favori)
- [7. Enregistrer les résultats](#7-enregistrer-les-résultats)
  - [7.1 Exporter](#71-exporter)
  - [7.2 Annoter](#72-annoter)
  - [7.3 Image du flux de travail](#73-image-du-flux-de-travail)
  - [7.4 Avant/après](#74-avantaprès)
  - [7.5 Processing Clip](#75-processing-clip)
  - [7.6 Fondu](#76-fondu)
- [8. Réglages et entretien](#8-réglages-et-entretien)
  - [8.1 Outils externes](#81-outils-externes)
  - [8.2 Catalogues pour travailler sans internet](#82-catalogues-pour-travailler-sans-internet)
  - [8.3 Langue et mises à jour](#83-langue-et-mises-à-jour)
  - [8.4 Projets et espace disque](#84-projets-et-espace-disque)
  - [8.5 Signaler un problème](#85-signaler-un-problème)
- [9. Aide en cas de problème](#9-aide-en-cas-de-problème)
- [10. Raccourcis clavier](#10-raccourcis-clavier)

---

## 1. Premiers pas

SmartAstro transforme l'image empilée de votre télescope intelligent en une astrophoto finie. Le programme vous guide à travers le traitement en six phases. Chaque étape mesure votre image et règle elle-même ses curseurs. Un clic sur **Appliquer** suffit donc souvent. Votre image d'origine n'est jamais modifiée.

### 1.1 Ce qu'il vous faut

<img src="../img/manual/fr/first_found.jpg" align="right" width="385" alt="Ce qu'il vous faut">

SmartAstro est un seul fichier EXE pour Windows. Il n'y a rien à installer : placez le fichier dans son propre dossier et lancez-le de là. Au premier démarrage, vous choisissez votre langue. SmartAstro cherche ensuite sur votre PC les programmes avec lesquels il travaille et affiche ce qu'il a trouvé.

- **GraXpert** (gratuit) retire les gradients, réduit le bruit et améliore la netteté.
- **StarNet** (gratuit) retire les étoiles pour que vous puissiez travailler la nébuleuse seule.
- **Cosmic Clarity** (gratuit) améliore la netteté et réduit le bruit.
- **SyQon** (compte gratuit) améliore la netteté, réduit le bruit et retire les étoiles.
- **RC Astro** (payant, pas nécessaire) apporte BlurXTerminator, NoiseXTerminator et StarXTerminator.

Le mieux est de télécharger au moins GraXpert et StarNet avant votre première image. Sans StarNet, StarXTerminator ou SyQon, il est impossible de retirer les étoiles. Le chapitre 8.1 montre comment configurer et tester ces programmes.

<br clear="right">

### 1.2 Quelles images vous pouvez ouvrir

SmartAstro lit les formats FITS, XISF (PixInsight), TIFF, PNG et JPG. L'idéal est l'image empilée linéaire, telle que l'enregistre le télescope ou le logiciel d'empilement. Faites simplement glisser les fichiers sur la fenêtre ou utilisez **Fichier › Ouvrir image(s)**. SmartAstro reconnaît ce qui va ensemble et superpose précisément les fichiers à l'aide des étoiles.

| Ce que vous ouvrez | Ce que SmartAstro en fait |
|---|---|
| **Un fichier** | Une image couleur ou une image bi-bande. |
| **Deux fichiers bi-bande** (Hα/OIII et SII/OIII) | Une image avec du vrai soufre pour la palette Hubble. |
| **Deux ou trois filtres séparés** (p. ex. Ha, OIII, SII) | Une image couleur à partir des raies d'émission. |
| **Plusieurs images empilées du même objet** | Une image avec moins de bruit. Celles du même appareil et du même filtre comptent selon leur temps de pose. |
| **La même galaxie sans et avec filtre bi-bande** (p. ex. Seestar IRCUT et LP) | L'image naturelle, plus les régions rouges d'hydrogène du second fichier (étape **Ajouter le Hα**, chapitre 4.2). |

<img src="../img/manual/fr/filter_dialog.jpg" align="right" width="364" alt="Quelles images vous pouvez ouvrir">

Après le chargement, SmartAstro demande quel **filtre a servi à la prise de vue**. Le plus souvent, il est déjà indiqué dans le fichier et vous confirmez simplement avec **Oui, exact**. La réponse est importante : elle détermine comment les couleurs sont calibrées et si le rendu Hubble est proposé.

<br clear="right">

### 1.3 Votre première image en sept étapes

1. Faites glisser votre image sur la fenêtre et confirmez le filtre.
2. À gauche, la première étape vous attend : **Recadrer**. Cliquez sur **Appliquer**.
3. Cliquez sur **Étape suivante →** pour avancer étape par étape. **Appliquer** calcule une étape, **Passer** la laisse de côté.
4. Après **Étirer**, l'image devient claire et vous voyez ce qu'elle contient vraiment.
5. Pour les nébuleuses prises avec un filtre bi-bande, choisissez vos couleurs à l'étape **Hubble Studio**.
6. **Remettre les étoiles** remet les étoiles dans l'image, puis **Réduction fine du bruit** lisse le dernier grain.
7. Cliquez en haut à droite sur **Enregistrer le résultat**.

> **Vous êtes pressé ?** Le bouton **Flux automatique** de la barre de menus effectue toutes les étapes tout seul, pour une image ou un dossier entier (chapitre 6).

<p align="center"><img src="../img/manual/fr/start_page.jpg" width="614" alt="Votre première image en sept étapes"><br><sub>La page d'accueil : déposez un fichier, ouvrez un projet ou lancez directement le flux automatique. Les projets récents figurent en dessous.</sub></p>

## 2. La fenêtre du programme

### 2.1 Vue d'ensemble

<p align="center"><img src="../img/manual/fr/window_full.jpg" width="100%" alt="Vue d'ensemble"></p>

1. **Barre de titre** avec les boutons pour le dossier et les projets, et tous les menus.
2. **Phases :** les six parties du traitement.
3. **Étapes** de la phase choisie.
4. **Options** de l'étape choisie.
5. **Image** avec les barres d'outils au-dessus.
6. **Instantanés :** chaque étape calculée sous forme de petite image.
7. **Enregistrer le résultat** et, en dessous, les boutons pour retourner et pivoter.

### 2.2 Barre de titre

<p align="center"><img src="../img/manual/fr/titlebar.jpg" width="100%" alt="Barre de titre"></p>

- **Maison :** choisir le dossier de travail. SmartAstro y range toutes les images et les données des projets.
- **Feuille :** tout vider et recommencer.
- **Disquette** et **dossier :** enregistrer le projet et ouvrir un projet.
- **Menus :** le chapitre 3 explique chaque commande.
- **Tasse :** version, contact et soutien sur Ko-fi.
- **Point d'interrogation :** guide rapide, manuel, tutoriel vidéo et licences.

### 2.3 Phases et étapes

<img src="../img/manual/fr/phases.jpg" align="right" width="385" alt="Phases et étapes">

Chaque carte représente une phase. Sa petite constellation gagne une étoile à chaque étape terminée. Le nombre en dessous indique combien d'étapes sont faites. Un clic sur une carte affiche ses étapes.

<br clear="right">

<img src="../img/manual/fr/steplist.jpg" align="right" width="385" alt="Phases et étapes">

Dans la liste des étapes, une étoile dorée signifie terminé et une étoile vide, à faire. Les étapes passées sont grises. Vous pouvez déplacer les étapes à la souris au sein de leur phase. **+ Insérer une fonction** ajoute une étape, par exemple une seconde fois **Réduire le bruit**.

Des traits de couleur montrent le chemin à travers la nuit : au début, le ciel a le bleu du crépuscule, à la fin le jour se lève. Vous voyez ainsi toujours où vous en êtes.

<br clear="right">

### 2.4 Options

<img src="../img/manual/fr/opt_localcontrast.jpg" align="right" width="343" alt="Options">

C'est ici que vous réglez l'étape choisie. Les valeurs de départ sont mesurées sur votre image.

- **Outil** : s'il existe plusieurs méthodes, choisissez-en une ici. **Tout comparer** les calcule toutes et les affiche côte à côte.
- **Curseurs :** **↺ Auto** ramène un curseur à la valeur mesurée, **Valeurs recommandées** les ramène tous.
- **Aperçu en direct** : montre aussitôt chaque changement dans l'image. Il n'est appliqué qu'avec **Appliquer**.
- **Utiliser SmartMask** : l'étape n'agit que dans la nébuleuse ou la galaxie, le ciel reste calme. **Force du masque** 1 serre l'objet de près, 0 vaut pour toute l'image. **Afficher le masque sur l'image** rend le masque visible.
- **Appliquer** calcule l'étape et crée un instantané.
- **Passer** laisse l'étape de côté, **↺** l'annule.
- **← Étape précédente** et **Étape suivante →** changent seulement d'étape, sans rien calculer.

Si un programme externe n'est pas encore configuré, **⚙ Configurer le chemin** apparaît à côté de l'outil. Un clic mène directement aux réglages.

<br clear="right">

### 2.5 Image et barres d'outils

<p align="center"><img src="../img/manual/fr/toolbars.jpg" width="100%" alt="Image et barres d'outils"></p>

- **Ajuster** montre l'image entière, **100 %** un point d'écran par point d'image. La molette zoome, un glissement déplace l'image.
- **Comparaison A/B** et **Vers la fenêtre de comparaison** comparent différents états (chapitre 2.7).
- **Infos**, **Grille**, **Objets** et **Échelle** affichent des informations sur l'image. Si la position dans le ciel n'est pas encore connue, SmartAstro la cherche automatiquement.
- **Horizontal**, **Vertical** et **90°** retournent et pivotent l'image. Tous les instantanés tournent avec elle, c'est donc un peu plus long en fin de traitement.
- À droite figurent la taille de l'image et son état : **linéaire** (encore sombre, telle qu'elle sort de l'empilement) ou **étirée**.

### 2.6 Instantanés

<img src="../img/manual/fr/snapbar.jpg" align="right" width="218" alt="Instantanés">

Chaque étape calculée est conservée à droite sous forme d'instantané, avec une petite image, l'outil et les valeurs. Rien ne se perd et vous pouvez revenir en arrière à tout moment.

- **Double-clic :** retour à cet état. L'étape s'ouvre avec les valeurs utilisées alors. Les instantanés suivants pâlissent et restent là jusqu'à ce que vous appliquiez de nouveau une étape.
- **Clic droit › Utiliser pour la comparaison A/B :** cet instantané devient l'image « avant ». Une étoile le signale.
- **Clic droit › Vers la fenêtre de comparaison :** ouvre l'instantané dans sa propre fenêtre.
- **Clic droit › Modifier la description :** vos propres mots pour l'instantané. Ils figurent aussi sur l'image du flux de travail.
- **Ajouter une image** : vous avez retouché l'image dans un autre programme ? Ramenez-la ici et continuez au même endroit.
- **Ctrl+Z** annule la dernière étape.

Les instantanés se trouvent dans le dossier de travail. Ils sont conservés durablement quand vous enregistrez le projet (chapitre 8.4). Si SmartAstro s'arrête un jour de façon inattendue, il vous propose de reprendre là où vous en étiez au démarrage suivant.

<br clear="right">

### 2.7 Comparer

<p align="center"><img src="../img/manual/fr/ab_compare.jpg" width="48%" alt="Comparer"> <img src="../img/manual/fr/layers_on.jpg" width="48%" alt="Comparer"><br><sub>À gauche, la comparaison A/B entre deux états ; à droite, infos, noms des objets et échelle sur l'image</sub></p>

- **Comparaison A/B** (Ctrl+B) : une ligne partage l'image. À gauche, vous voyez l'état marqué « avant », à droite l'état actuel. Faites glisser la ligne dans un sens et dans l'autre. Une seconde ligne au bord partage l'image dans l'autre sens.
- **Vers la fenêtre de comparaison** (Ctrl+K) : ouvre autant d'états que vous voulez dans leurs propres fenêtres, même sur un second écran. Avec **Liés**, toutes les fenêtres zooment et se déplacent ensemble.

## 3. Les menus

### 3.1 Fichier

<p align="center"><img src="../img/manual/fr/menu_file.jpg" width="260" alt="Fichier"></p>

| Commande | Ce qu'elle fait |
|---|---|
| **Nouveau** | Vide tout, comme après un nouveau démarrage. |
| **Ouvrir image(s)** | Ouvre une image ou plusieurs fichiers qui vont ensemble. |
| **Enregistrer le projet** | Enregistre le travail avec tous les instantanés. |
| **Ouvrir un projet** | Ouvre un projet et reprend exactement là. |
| **Afficher l'en-tête FITS** | Affiche les données de prise de vue du fichier FITS. |
| **Libérer de l'espace** | Trouve les anciens projets et libère de la place (chapitre 8.4). |
| **Quitter** | Ferme SmartAstro et propose d'abord d'enregistrer. |

### 3.2 Sortie

<p align="center"><img src="../img/manual/fr/menu_output.jpg" width="260" alt="Sortie"></p>

| Commande | Ce qu'elle fait |
|---|---|
| **Exporter** | Enregistre l'image affichée en JPG, PNG, TIFF ou FITS. |
| **Noms des objets** | Noms des nébuleuses, galaxies et amas dans l'image. |
| **Signature** | Votre nom ou votre logo dans l'image. |
| **Encadré d'informations** | Un petit encadré avec les données de l'objet. |
| **Image du flux de travail** | Toutes les étapes en mosaïque sur une seule image. |
| **Avant/après** | L'image empilée et le résultat côte à côte. |
| **Processing Clip** | Le chemin vers l'image finie en courte vidéo. |

Le chapitre 7 explique toutes les sorties.

### 3.3 Affichage

<p align="center"><img src="../img/manual/fr/menu_view.jpg" width="250" alt="Affichage"></p>

| Commande | Ce qu'elle fait |
|---|---|
| **Vers la fenêtre de comparaison** | Ouvre l'état affiché dans sa propre fenêtre. |
| **Comparaison A/B** | Active ou désactive la comparaison de deux états. |
| **Ajuster**, **100 %** | Image entière ou grossissement complet. |
| **Retourner horizontalement**, **Retourner verticalement** | Retourne l'image avec tous les instantanés. |
| **Pivoter de 90° dans le sens horaire** | Pivote l'image avec tous les instantanés. |
| **Activer/désactiver les info-bulles** | De courtes explications sous la souris et dans les options. |

### 3.4 Flux de travail

<p align="center"><img src="../img/manual/fr/menu_workflow.jpg" width="250" alt="Flux de travail"></p>

| Commande | Ce qu'elle fait |
|---|---|
| **Annuler la dernière étape** | Annule la dernière étape calculée. |
| **Enregistrer le flux de travail** | Enregistre l'ordre, les outils et les valeurs des étapes. |
| **Charger un flux de travail** | Charge un flux de travail enregistré. |
| **Gérer les flux de travail** | Choisir un favori, charger ou supprimer des flux (chapitre 6.5). |
| **Revenir au standard** | Revient au flux de travail standard. |

### 3.5 Fondu, flux automatique et YouTube

Ces trois commandes sont des boutons et s'ouvrent directement.

- **Fondu** mélange deux instantanés avec une transition douce (chapitre 7.6).
- **Flux automatique** traite tout seul une image ou un dossier entier (chapitre 6).
- **YouTube** ouvre dans le navigateur la chaîne avec les tutoriels vidéo.

### 3.6 Réglages

<p align="center"><img src="../img/manual/fr/menu_settings.jpg" width="260" alt="Réglages"></p>

| Commande | Ce qu'elle fait |
|---|---|
| **Programmes externes** | Chercher, tester et configurer les programmes externes. |
| **Catalogue d’étoiles (hors ligne)** | Catalogues d'étoiles pour travailler sans internet. |
| **Langue** | Cinq langues, prise en compte après un redémarrage. |
| **Rechercher des mises à jour** | Cherche une nouvelle version. |
| **Signaler un problème** | Crée un fichier pour signaler un problème. |
| **Ouvrir le fichier journal** | Ouvre le journal du programme. |
| **Afficher le dossier des journaux** | Affiche le dossier des journaux. |

Vous en saurez plus au chapitre 8.

## 4. Phases et étapes

Ce chapitre parcourt toutes les étapes dans l'ordre du flux de travail standard. À côté du texte, vous voyez les options, et en dessous un exemple réel. Les exemples montrent la **nébuleuse de l'Amérique du Nord (NGC 7000)** et **IC 410**, prises avec un filtre bi-bande, ainsi que les galaxies **M 51** et **M 33** en couleurs naturelles.

### 4.1 Phase Préparer

Cette phase nettoie l'image empilée. L'image est encore linéaire, SmartAstro ne l'éclaircit que pour l'affichage.

#### 4.1.1 Recadrer

<img src="../img/manual/fr/opt_crop.jpg" align="right" width="250" alt="Recadrer">

Coupe les bords irréguliers laissés par l'empilement. De préférence en première étape, pour que les bords ne gênent pas les étapes suivantes.<br><i>Terme technique : SmartCrop</i>

L'empilement laisse sur les bords des zones avec peu de poses et beaucoup de bruit. Tirez le cadre par ses poignées ou laissez-le se placer :

- **✦ Smart Crop** tourne l'image pour que le cadre garde le plus possible de la zone avec un bon signal.
- **Retirer les bords vides** ne coupe que les bords noirs.
- **Afficher le bruit** colore les zones bruitées.
- **Angle** tourne l'image à la main, **Format** fixe un format.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_crop_1.jpg" width="48%" alt="Recadrer"> <img src="../img/manual/common/step_crop_2.jpg" width="48%" alt="Recadrer"><br><sub>Image empilée d'IC 410 aux bords irréguliers, puis après Smart Crop</sub></p>

#### 4.1.2 Trouver la position

<img src="../img/manual/fr/opt_solve.jpg" align="right" width="302" alt="Trouver la position">

Détermine quelle partie du ciel figure sur l'image en comparant les étoiles au catalogue Gaia. La calibration des couleurs, les noms des objets et l'encadré d'informations en ont besoin. Internet n'est nécessaire que la première fois pour cette partie du ciel.<br><i>Terme technique : Plate solving</i>

Normalement, **Appliquer** suffit, la recherche prend quelques secondes. SmartAstro affiche ensuite les coordonnées, le champ et la rotation. Avec le catalogue d'étoiles du chapitre 8.2, cela marche aussi sans internet.

<br clear="right">

#### 4.1.3 Retirer les pixels chauds

<img src="../img/manual/fr/opt_cosmetic.jpg" align="right" width="302" alt="Retirer les pixels chauds">

Trouve des pixels isolés trop clairs (chauds, rouges) ou trop sombres (froids, bleus) et les remplace par leur entourage. Les valeurs viennent de votre image ; les cœurs des étoiles sont protégés.<br><i>Terme technique : Cosmetic Correction</i>

Le diagramme montre combien de pixels sortent du lot. Les seuils sont mesurés sur votre image. Plus la valeur est petite, plus de pixels sont remplacés. **Afficher dans l'image** signale les endroits trouvés.

<br clear="right">

#### 4.1.4 Retirer le gradient

<img src="../img/manual/fr/opt_gradient.jpg" align="right" width="302" alt="Retirer le gradient">

Retire la pollution lumineuse et la luminosité inégale du fond, pour que le ciel soit partout aussi sombre.<br><i>Terme technique : Background Extraction</i>

- **SmartGradient** sait où se trouvent les nébuleuses et les galaxies dans le ciel et les laisse tranquilles. Il n'a besoin d'aucun programme externe et convient à la plupart des images.
- **GraXpert** est l'autre possibilité. **Lissage** détermine la douceur du modèle du fond.
- **Comparer les deux** calcule les deux et les affiche côte à côte. Un clic choisit, **Reprendre** fait de cette variante le résultat.
- **Afficher le gradient** montre ce qui a été retiré. Si vous y voyez votre nébuleuse, c'était trop.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_gradient_1.jpg" width="31%" alt="Retirer le gradient"> <img src="../img/manual/common/step_gradient_2.jpg" width="31%" alt="Retirer le gradient"> <img src="../img/manual/common/step_gradient_3.jpg" width="31%" alt="Retirer le gradient"><br><sub>Nébuleuse de l'Amérique du Nord : avant, le gradient retiré, après</sub></p>

#### 4.1.5 Neutraliser le fond

<img src="../img/manual/fr/opt_bgneutral.jpg" align="right" width="302" alt="Neutraliser le fond">

Rend le fond de ciel gris neutre. Automatique : SmartAstro trouve lui-même les zones de ciel les plus sombres et sans étoiles (aucun rectangle nécessaire) et y égalise les trois canaux de couleur par un décalage. Force 100 % = totalement neutre ; moins garde un peu de la teinte d'origine du ciel.<br><i>Terme technique : Background Neutralization</i>

<br clear="right">

<p align="center"><img src="../img/manual/common/step_bgneutral_1.jpg" width="48%" alt="Neutraliser le fond"> <img src="../img/manual/common/step_bgneutral_2.jpg" width="48%" alt="Neutraliser le fond"><br><sub>M 51 : avant et après. Les couleurs sont renforcées ici pour rendre l'effet visible.</sub></p>

### 4.2 Phase Calibrer

#### 4.2.1 Calibration des couleurs

<img src="../img/manual/fr/opt_spcc.jpg" align="right" width="302" alt="Calibration des couleurs">

Donne des couleurs fidèles : la luminosité de chaque étoile en rouge, vert et bleu est comparée à son spectre mesuré par Gaia, selon la caméra et le filtre. Ensuite, une étoile semblable au Soleil est blanche et le ciel gris neutre.<br><i>Terme technique : SPCC</i>

SmartAstro lit la caméra et le filtre dans le fichier. Vérifiez le choix si vous avez utilisé votre propre filtre. Pour les filtres bi-bande, vous pouvez régler les largeurs de bande en nanomètres. **Avec un filtre, seules les étoiles sont calibrées. La nébuleuse reste telle quelle**

Les spectres des étoiles viennent d'internet ou du catalogue local (chapitre 8.2).

<br clear="right">

<p align="center"><img src="../img/manual/common/step_spcc_1.jpg" width="48%" alt="Calibration des couleurs"> <img src="../img/manual/common/step_spcc_2.jpg" width="48%" alt="Calibration des couleurs"><br><sub>M 51 : avant et après. Les couleurs sont renforcées ici pour rendre l'effet visible.</sub></p>

#### 4.2.2 Retirer la dominante verte

<img src="../img/manual/fr/opt_scnr.jpg" align="right" width="302" alt="Retirer la dominante verte">

Retire une dominante verte. La force est mesurée sur l'image ; en général bien moins que 1 suffit, sinon le ciel devient rougeâtre.<br><i>Terme technique : SCNR</i>

<br clear="right">

<p align="center"><img src="../img/manual/common/step_scnr_1.jpg" width="48%" alt="Retirer la dominante verte"> <img src="../img/manual/common/step_scnr_2.jpg" width="48%" alt="Retirer la dominante verte"><br><sub>M 51 : la dominante verte a disparu, les bras spiraux sont de nouveau bleutés.</sub></p>

#### 4.2.3 Ajouter le Hα

<img src="../img/manual/fr/opt_halpha.jpg" align="right" width="302" alt="Ajouter le Hα">

Reprend les régions rouges d’hydrogène d’une galaxie dans l’image prise avec un filtre bi-bande et les ajoute à l’image prise sans ce filtre. Les étoiles et le ciel gardent leur couleur. 0,25 est discret, 0,5 moyen, 1 fort, 0 laisse l’image inchangée.<br><i>Terme technique : Hα d’un second fichier</i>

Cette étape est réservée aux galaxies. Elle est verrouillée tant qu'un seul fichier est ouvert et elle est alors simplement passée. Voici comment faire :

1. Ouvrez les deux images empilées ensemble, par exemple IRCUT et LP.
2. SmartAstro demande ce que vous voulez faire. Choisissez **Ajouter le Hα**.
3. Traitez l'image naturelle comme d'habitude. Cette étape ajoute les régions rouges.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_halpha_1.jpg" width="48%" alt="Ajouter le Hα"> <img src="../img/manual/common/step_halpha_2.jpg" width="48%" alt="Ajouter le Hα"><br><sub>M 33 : l'image naturelle, puis avec le Hα ajouté</sub></p>

### 4.3 Phase Clarifier

#### 4.3.1 Accentuer

<img src="../img/manual/fr/opt_sharpen.jpg" align="right" width="302" alt="Accentuer">

Rend les détails flous à cause de l'air et de l'optique. Fonctionne le mieux tant que l'image est encore linéaire.<br><i>Terme technique : Deconvolution</i>

**Trouver les valeurs recommandées** essaie plusieurs forces sur votre image et vérifie si du bruit ou des anneaux sombres apparaissent autour des étoiles. **Manuel** n'a besoin d'aucun programme externe. GraXpert doit charger une fois ses modèles de netteté, le bouton **⤓ Charger les modèles** explique comment.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_sharpen_1.jpg" width="48%" alt="Accentuer"> <img src="../img/manual/common/step_sharpen_2.jpg" width="48%" alt="Accentuer"><br><sub>M 51 : les bras spiraux et les étoiles gagnent en finesse.</sub></p>

#### 4.3.2 Réduire le bruit

<img src="../img/manual/fr/opt_denoise.jpg" align="right" width="302" alt="Réduire le bruit">

Lisse le bruit granuleux, surtout dans le fond sombre. Trop rend l'image cireuse.<br><i>Terme technique : Noise Reduction</i>

Ici aussi, **Trouver les valeurs recommandées** mesure ce que votre image supporte. **Couleur** lisse le bruit coloré séparément de la luminosité. Mieux vaut laisser un peu de grain : la dernière étape, **Réduction fine du bruit**, fera le ménage plus tard.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_denoise_1.jpg" width="48%" alt="Réduire le bruit"> <img src="../img/manual/common/step_denoise_2.jpg" width="48%" alt="Réduire le bruit"><br><sub>M 51 : le bruit coloré du ciel disparaît, la galaxie garde sa structure.</sub></p>

#### 4.3.3 Retirer les étoiles

<img src="../img/manual/fr/opt_starless.jpg" align="right" width="302" alt="Retirer les étoiles">

Sépare les étoiles de la nébuleuse. La nébuleuse peut alors être travaillée plus fortement ; les étoiles reviennent à la fin.<br><i>Terme technique : Star Removal</i>

- **Afficher les étoiles** et **Afficher le masque d'étoiles** montrent ce qui a été retiré.
- **Approfondi (plus long)** aide quand il reste des étoiles. L'outil travaille alors avec plus de soin et met nettement plus de temps.
- **Tout comparer** calcule tous les outils configurés et les affiche côte à côte.

> Le modèle gratuit de SyQon (Axiom Mini) peut laisser des résidus et de fausses couleurs. Vérifiez ensuite l'image ou utilisez StarNet.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_starless_1.jpg" width="31%" alt="Retirer les étoiles"> <img src="../img/manual/common/step_starless_2.jpg" width="31%" alt="Retirer les étoiles"> <img src="../img/manual/common/step_starless_3.jpg" width="31%" alt="Retirer les étoiles"><br><sub>Avec étoiles, sans étoiles, et les étoiles retirées</sub></p>

### 4.4 Phase Étirer

#### 4.4.1 Étirer

<img src="../img/manual/fr/opt_stretch.jpg" align="right" width="302" alt="Étirer">

Rend visible l'image brute presque noire en éclaircissant ses parties sombres. L'étape la plus importante.<br><i>Terme technique : Stretch</i>

Avant le premier étirement, SmartAstro calcule le **SmartMask**. Il indique au programme où se trouvent votre objet et le ciel. Cela n'arrive qu'une fois par image et se fait en partie à l'avance en arrière-plan.

- **SmartStretch** étire l'objet et le ciel séparément et convient à presque toutes les images.
- **Étirement équilibré** et **Étirement hybride** étirent de façon uniforme et donnent un rendu plus doux.
- **Étirement des tons moyens** est la méthode classique.
- **Tout comparer** montre les quatre côte à côte.

Les réglages les plus importants de **SmartStretch** :

- **Force** : Étire toute l'image davantage (droite) ou moins (gauche). 0 = mesuré sur l'image.
- **Luminosité du fond** : Luminosité du ciel vide dans l'image finale. La bande montre le vrai ciel de votre image à chaque position du curseur. S’applique à tous les étirements à la fois, aussi à « Tout comparer ». « Valeurs recommandées » rend à chacun sa propre valeur.
- **Structure** : À droite : plus de contraste là où l'objet a vraiment de la structure. À gauche : plus uniforme.
- **Luminosité des cœurs** : Luminosité des parties les plus claires de l'objet. À gauche, plus de détails sont gardés au centre.
- **Couleur dans l'objet** : À droite plus intense, à gauche plus calme. Le réglage automatique évite une image criarde.
- **Extensions faibles** : Les parties très faibles reliées à l'objet (queues de marée, bras extérieurs, panache ténu) sont légèrement rehaussées comme une lueur douce. Le ciel vide reste tel quel. 0 = désactivé.
- **Fond laiteux** : Pose les structures de SmartStretch sur le fond doux et laiteux de l'étirement Hybrid. Seule la luminosité à grande échelle vient de Hybrid ; les structures fines, les couleurs et le grain restent ceux de SmartStretch. 0 = désactivé, 1 = fond entièrement comme Hybrid.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_stretch_1.jpg" width="48%" alt="Étirer"> <img src="../img/manual/common/step_stretch_2.jpg" width="48%" alt="Étirer"><br><sub>La nébuleuse de l'Amérique du Nord sans étoiles : linéaire (elle est vraiment aussi sombre) et étirée</sub></p>

<p align="center"><img src="../img/manual/fr/dock_stretch.jpg" width="650" alt="Étirer"><br><sub>L'histogramme sous l'image : tirez une colonne vers le haut et cette plage de luminosité s'éclaircit. Un double-clic la réinitialise.</sub></p>

#### 4.4.2 Courbes

<img src="../img/manual/fr/opt_curves.jpg" align="right" width="302" alt="Courbes">

Éclaircit la nébuleuse ou la galaxie, ou assombrit un peu le ciel. La courbe commence neutre et ne change rien. Cinq points se placent aux endroits caractéristiques de votre image : ciel, structures fines, objet, structures claires et cœurs.<br><i>Terme technique : Curves</i>

Pointez l'un des points et SmartAstro indique dans l'image où il agit. Un double-clic réinitialise le point. Il existe aussi des courbes toutes prêtes : **Doux**, **Fort**, **Ciel sombre** et **Objet plus clair**.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_curves_1.jpg" width="48%" alt="Courbes"> <img src="../img/manual/common/step_curves_2.jpg" width="48%" alt="Courbes"><br><sub>Avant et après : un peu plus de contraste, le ciel reste calme.</sub></p>

### 4.5 Phase Couleur

#### 4.5.1 Hubble Studio

<img src="../img/manual/fr/opt_hubble.jpg" align="right" width="302" alt="Hubble Studio">

L’hydrogène devient doré, l’oxygène bleu, comme sur les célèbres images de Hubble. SmartAstro mesure l’image et règle tout pour obtenir les couleurs Hubble typiques ; vous choisissez seulement la variante. Dans Hubble Studio, vous pouvez régler chaque étape séparément : palette, structure, couleurs cibles et bande de couleur. Conçu pour les images bi-bande et à bande étroite.<br><i>Terme technique : Hubble Palette</i>

Cette étape est passée pour les images couleur sans filtre. Le chapitre 5 explique tout sur Hubble Studio et son mode Expert.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_hubble_1.jpg" width="48%" alt="Hubble Studio"> <img src="../img/manual/common/step_hubble_2.jpg" width="48%" alt="Hubble Studio"><br><sub>La nébuleuse rouge devient dorée et bleue, ici avec la palette Soft.</sub></p>

#### 4.5.2 Décaler les couleurs

<img src="../img/manual/fr/opt_colorshift.jpg" align="right" width="302" alt="Décaler les couleurs">

Fait tourner certaines couleurs vers leurs voisines sans changer la luminosité. Cela se fait automatiquement seulement après le look Hubble. Les images aux couleurs naturelles restent inchangées.<br><i>Terme technique : Selective Color</i>

Chaque curseur fait glisser une couleur vers ses voisines. La bande colorée montre dans quel sens. Un jaune vif devient ainsi orange, ou un turquoise devient bleu.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_colorshift_1.jpg" width="48%" alt="Décaler les couleurs"> <img src="../img/manual/common/step_colorshift_2.jpg" width="48%" alt="Décaler les couleurs"><br><sub>Avant et après avec les valeurs automatiques</sub></p>

#### 4.5.3 Saturation

<img src="../img/manual/fr/opt_saturation.jpg" align="right" width="302" alt="Saturation">

Rend les couleurs plus intenses ou plus calmes, toutes ensemble ou chaque couleur séparément.

**Toutes les couleurs** modifie toute l'image, en dessous vous réglez chaque couleur séparément. Moins, c'est souvent mieux : des couleurs trop fortes rendent les dégradés agités.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_saturation_1.jpg" width="48%" alt="Saturation"> <img src="../img/manual/common/step_saturation_2.jpg" width="48%" alt="Saturation"><br><sub>Avant et après avec les valeurs automatiques</sub></p>

### 4.6 Phase Affiner

Les trois premières étapes sont volontairement réglées avec retenue. Dans les exemples, les valeurs sont plus fortes pour bien montrer l'effet.

#### 4.6.1 Contraste local

<img src="../img/manual/fr/opt_localcontrast.jpg" align="right" width="302" alt="Contraste local">

Fait mieux ressortir les structures de la nébuleuse, sans augmenter le bruit du fond.<br><i>Terme technique : Local Contrast</i>

- **Taille des structures** : À gauche filaments fins, à droite grandes formes.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_localcontrast_1.jpg" width="48%" alt="Contraste local"> <img src="../img/manual/common/step_localcontrast_2.jpg" width="48%" alt="Contraste local"><br><sub>Avant et après avec une force de 0,80</sub></p>

#### 4.6.2 Retirer le voile

<img src="../img/manual/fr/opt_veil.jpg" align="right" width="302" alt="Retirer le voile">

Retire un voile laiteux de la nébuleuse et donne plus de profondeur.<br><i>Terme technique : Veil</i>

<br clear="right">

<p align="center"><img src="../img/manual/common/step_veil_1.jpg" width="48%" alt="Retirer le voile"> <img src="../img/manual/common/step_veil_2.jpg" width="48%" alt="Retirer le voile"><br><sub>Avant et après avec une force de 0,70</sub></p>

#### 4.6.3 Transparence de la nébuleuse

<img src="../img/manual/fr/opt_transparency.jpg" align="right" width="302" alt="Transparence de la nébuleuse">

Rend les nébuleuses denses plus transparentes, pour mieux voir les couches à l'intérieur.<br><i>Terme technique : Nebula Transparency</i>

<br clear="right">

<p align="center"><img src="../img/manual/common/step_transparency_1.jpg" width="48%" alt="Transparence de la nébuleuse"> <img src="../img/manual/common/step_transparency_2.jpg" width="48%" alt="Transparence de la nébuleuse"><br><sub>Avant et après avec une force de 0,80</sub></p>

#### 4.6.4 Remettre les étoiles

<img src="../img/manual/fr/opt_stars.jpg" align="right" width="302" alt="Remettre les étoiles">

Remet les étoiles dans l'image. Vous choisissez leur taille, leur luminosité et leur couleur.<br><i>Terme technique : Réintégrer les étoiles</i>

- **Taille des étoiles** : Plus petit : étoiles fines et discrètes, la nébuleuse ressort. Plus grand : les étoiles faibles deviennent aussi visibles.
- **Netteté des étoiles** : Affine le bord des étoiles, leur centre garde la même luminosité. 0 = sans accentuation. La limite est vérifiée sur l’image, afin d’éviter anneaux et halos sombres.
- **Atténuer les halos** : Resserre la lueur autour des étoiles brillantes, par exemple sur les images prises avec un filtre LP. Le centre des étoiles, les nébuleuses et les galaxies restent inchangés. Aucune étoile ne devient plus sombre que son entourage, donc pas de trous. 0 = désactivé.

**Luminosité des étoiles** et les trois curseurs de couleur changent la luminosité et la couleur des étoiles. Avec **Sans étoiles**, l'image reste sans étoiles, avec **Charger les étoiles** vous prenez votre propre image d'étoiles.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_stars_1.jpg" width="48%" alt="Remettre les étoiles"> <img src="../img/manual/common/step_stars_2.jpg" width="48%" alt="Remettre les étoiles"><br><sub>Sans étoiles, puis avec les étoiles remises</sub></p>

#### 4.6.5 Réduction fine du bruit

<img src="../img/manual/fr/opt_finedn.jpg" align="right" width="302" alt="Réduction fine du bruit">

Lisse le grain restant dans l'image étirée. Quatre modèles d'IA basés sur SCUNet travaillent ensemble, 0,25 est la force habituelle. Le calcul prend une à trois minutes selon l'image ; ensuite, toute autre force est disponible immédiatement.<br><i>Terme technique : SCUNet</i>

Avant le calcul, SmartAstro estime la durée. Sur un PC lent, vous pouvez choisir moins de quatre réseaux d'IA, la différence se voit à peine.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_finedn_1.jpg" width="48%" alt="Réduction fine du bruit"> <img src="../img/manual/common/step_finedn_2.jpg" width="48%" alt="Réduction fine du bruit"><br><sub>Un morceau de ciel fortement agrandi : le grain restant est lissé.</sub></p>

## 5. Hubble Studio

Le rendu Hubble ne montre pas ce que verrait l'œil, mais quels gaz brillent : l'hydrogène (Hα) et le soufre (S-II) en doré et rouille, l'oxygène (O-III) en bleu. Il vous faut une image prise avec un filtre bi-bande ou avec des filtres séparés à bande étroite.

### 5.1 Trois chemins vers le rendu Hubble

- **Un clic :** choisissez une palette à l'étape **Hubble Studio** et cliquez sur **Appliquer**. SmartAstro règle tout.
- **Simple :** **Ouvrir Hubble Studio** vous guide en cinq étapes avec peu de curseurs.
- **Expert :** un clic sur le sélecteur en haut du studio. Il propose douze palettes et tous les réglages en six étapes.

<p align="center"><img src="../img/manual/fr/studio_window.jpg" width="780" alt="Trois chemins vers le rendu Hubble"><br><sub>Hubble Studio en mode Simple. L'image montre aussitôt chaque changement.</sub></p>

Partout dans le studio, les mêmes règles s'appliquent :

- Tous les curseurs partent de valeurs mesurées sur votre image. **↺ Auto** rétablit une valeur, **Tout automatique** réinitialise tout.
- Vous pouvez suivre les étapes dans l'ordre ou cliquer directement sur une carte en haut.
- **Appliquer et revenir** calcule le rendu dans l'image et crée un instantané. Jusque-là, votre image reste inchangée.
- **Annuler** quitte le studio sans rien changer.

### 5.2 Mode Simple

<p align="center"><img src="../img/manual/fr/st_lines.jpg" width="354" alt="Mode Simple"> <img src="../img/manual/fr/st_palette.jpg" width="266" alt="Mode Simple"><br><sub>Raies et palette</sub></p>

- **1 · Raies :** SmartAstro reconnaît les raies présentes dans l'image et soustrait la lumière de l'hydrogène qui a débordé dans le canal de l'oxygène. Vous réglez aussi le SmartMask ici.
- **2 · Palette :** **Soft** (doré et bleu délicats), **SHO** (classique), **HSO** (plus chaude), **Dynamique** (douce, de l'orange au turquoise) ou **Naturel** (hydrogène rouge, oxygène bleu).

<img src="../img/manual/fr/st_targets.jpg" align="right" width="270" alt="Mode Simple">

- **3 · Couleurs :** les teintes exactes pour **Rouille**, **Or** et **Bleu**. En dessous se trouve la **bande de couleurs** : tirez les poignées pour élargir ou rétrécir une couleur, ou choisissez **étroite**, **moyenne** ou **large**. Les couleurs cibles et la bande agissent avec **Soft** et **SHO**.
- **4 · Structure :** **Structure** fait ressortir les détails et les bords, **Calme** lisse le bruit coloré dans les zones sombres.
- **5 · Finition :** **Force des couleurs** pour tout le rendu, plus trois contrôles.

<br clear="right">

<p align="center"><img src="../img/manual/fr/st_structure.jpg" width="51%" alt="Mode Simple"> <img src="../img/manual/fr/st_finish.jpg" width="44%" alt="Mode Simple"><br><sub>Structure et finition</sub></p>

### 5.3 Les trois contrôles

À la dernière étape, SmartAstro mesure votre image, dans les deux modes. Un point vert signifie que tout va bien. Un point jaune signale une faiblesse. Passez la souris dessus pour voir la valeur mesurée.

| Contrôle | Que faire s'il devient jaune |
|---|---|
| **Les raies ont des couleurs bien distinctes** | Revenez à **Couleurs** : écartez davantage le doré et le bleu ou augmentez la force des couleurs. |
| **Le bruit reste calme** | Activez le SmartMask, augmentez **Calme** ou réduisez la structure et la force des couleurs. |
| **Les cœurs brillants gardent leurs détails** | Réduisez la structure. En mode Expert, la forme de courbe **Protection du cœur** aide. |

Les points sont une indication, pas une interdiction. Vous pouvez aussi appliquer le rendu avec un point jaune.

### 5.4 Mode Expert

<p align="center"><img src="../img/manual/fr/expert_window.jpg" width="780" alt="Mode Expert"><br><sub>Le mode Expert, étape Palette</sub></p>

Le mode Expert est fait pour le travail à la main. Il reprend la palette du mode Simple et part de valeurs recommandées. Ne changez que ce qui ne vous plaît pas. À chaque étape, **SmartMask dans cette étape** décide si le ciel reste protégé.

#### 5.4.1 Étape 1 · Raies

<img src="../img/manual/fr/st_ex_lines.jpg" align="right" width="302" alt="Étape 1 · Raies">

Il s'agit ici de la lumière elle-même, avant les couleurs.

- **Renforcer O-III** : Facteur sur l’oxygène, 1 = comme mesuré.
- **Soustraire Hα de O-III** : Lumière de l’hydrogène qui passe dans le canal oxygène. La recommandation est mesurée sur ton image.
- **Structure Hα dans Hα** : Renforce les détails de l’hydrogène.
- **Structure Hα dans O-III** : Donne à l’oxygène faible des détails de l’hydrogène.
- **Structure Hα dans S-II** : Donne au soufre faible des détails de l’hydrogène.
- **S-II depuis Hα (a)** et **Séparation S-II (b)** : si votre image ne contient pas de soufre mesuré, SmartAstro le reconstitue à partir de l'hydrogène et de l'oxygène. Ces curseurs déterminent sa force et à quel point il se détache. Avec de vraies données S-II, vous trouvez à la place **Soustraire Hα de S-II** et **Soustraire le gradient résiduel S-II**.

<br clear="right">

#### 5.4.2 Étape 2 · Dynamique

<img src="../img/manual/fr/st_ex_dynamics.jpg" align="right" width="302" alt="Étape 2 · Dynamique">

Quelle est la luminosité des parties faibles d'une raie par rapport aux cœurs ? La forme de la courbe donne la direction :

- **Doux** : relève doucement les parties faibles, convient à la plupart des images.
- **Enveloppes** : fait fortement ressortir les enveloppes très faibles.
- **Linéaire** : modifie toute la raie de façon uniforme.
- **Protection du cœur** : retient les cœurs brillants pour qu'ils gardent leurs détails.

- **Dynamique O-III** : À droite, les zones faibles d’oxygène ressortent davantage.
- **Dynamique S-II** : À droite, les zones faibles de soufre ressortent davantage.
- **Égaliseur O-III** : À droite l’enveloppe s’éclaircit, à gauche le cœur.
- **Débruiter O-III et S-II** : Lisse le bruit dans les zones faibles des deux raies.

<br clear="right">

#### 5.4.3 Étape 3 · Palette

<img src="../img/manual/fr/st_ex_palette.jpg" align="right" width="302" alt="Étape 3 · Palette">

Douze palettes sont au choix. **Afficher toutes les palettes** les montre côte à côte, calculées à partir de votre propre image.

- **Rouge, vert, bleu :** la force de chaque canal de couleur. La raie dont il provient est indiquée entre parenthèses. **Lier rouge, vert et bleu** déplace les trois ensemble.
- **Équilibrer automatiquement** : mesure les trois raies dans la nébuleuse et les amène à la même force.
- **Voir seul** : montre un seul canal de couleur, uniquement pour regarder.
- **Séparation des canaux** : sépare mieux l'oxygène et l'hydrogène et donne des couleurs plus pures.
- **Ressemblance Hubble** : 1 donne les couleurs Hubble typiques, 0 le mélange pur.

<br clear="right">

#### 5.4.4 Étape 4 · Couleurs

<img src="../img/manual/fr/st_ex_colours.jpg" align="right" width="239" alt="Étape 4 · Couleurs">

Avec **Soft** et **SHO**, vous trouvez ici les couleurs cibles et la bande de couleurs, comme en mode Simple. S'y ajoutent :

- **Protection contre le magenta** : Réduit le magenta indésirable. La recommandation dépend de la quantité présente dans la nébuleuse.
- **Décaler le magenta** : Tourne seulement les tons magenta : à droite vers le rouge, à gauche vers le bleu.
- **Couleur d’une raie** : choisissez une raie et modifiez **Teinte**, **Force des couleurs** et **Luminosité** seulement là où cette raie domine.
- **Bords de couleur doux** : adoucit les transitions entre les bandes de couleurs.

<br clear="right">

#### 5.4.5 Étapes 5 et 6 · Luminosité et Finition

<img src="../img/manual/fr/st_ex_light.jpg" align="right" width="302" alt="Étapes 5 et 6 · Luminosité et Finition">

Normalement, la luminosité reste telle que vous l'avez étirée. Elle peut aussi venir d'une seule raie, les couleurs restent les mêmes. Hα offre le plus souvent les meilleurs détails et le moins de bruit.

- **Part de cette raie** : 1 = luminosité entièrement de la raie, 0 = comme étiré.
- **Profondeur** : À droite l’image est plus sombre et contrastée, à gauche plus claire. 1 = inchangé.

À la dernière étape, vous réglez **Force des couleurs**, **Calme** et **Force du look**. Vous y retrouvez aussi les trois contrôles du chapitre 5.3.

<br clear="right">

### 5.5 Les douze palettes

<p align="center"><img src="../img/manual/fr/all_palettes.jpg" width="100%" alt="Les douze palettes"><br><sub>Toutes les palettes, calculées à partir de la même image. Un clic reprend la palette dans le studio.</sub></p>

| Palette | Rouge · vert · bleu | Effet |
|---|---|---|
| **Soft** | comme SHO | Tons dorés et bleus délicats, bonne pour presque toutes les nébuleuses |
| **SHO** | S-II · Hα · O-III | Le rendu Hubble classique |
| **HSO** | Hα · S-II · O-III | Comme SHO, mais plus chaude |
| **Dynamique** | mélangé | Douce, de l'orange au turquoise selon l'endroit de l'image |
| **Naturel** | mélangé | Hydrogène rougeâtre, oxygène bleu |
| **Naturel Or** | mélangé | Comme Naturel, avec un soufre doré |
| **HOO** | Hα · O-III · O-III | Rouge et turquoise, idéale pour les images bi-bande |
| **OSH, OHS, OHH** | O-III d'abord | Ambiances bleues et turquoise pour expérimenter |
| **HOS, HSS** | Hα d'abord | Le rouge comme ton principal, avec S-II en bleu |

### 5.6 Bon à savoir

- Les valeurs du mode Expert sont enregistrées avec votre **projet**. Elles ne servent ni dans les fichiers de flux de travail ni dans le flux automatique, car elles ne conviennent qu'à cette image.
- De très petits objets comme la nébuleuse de la Lyre peuvent devenir gris en mode **Simple** avec la palette SHO si S-II a été pris séparément. Utilisez alors le mode **Expert** ou la palette **Soft**.
- La teinte n'est pas encore tout à fait à votre goût ? Les étapes **Décaler les couleurs** et **Saturation** viennent juste après.

## 6. Le flux automatique

Le flux automatique traite tout seul une image ou un dossier entier. Il utilise les mêmes fonctions que la fenêtre principale et mesure à nouveau les valeurs pour chaque image.

<p align="center"><img src="../img/manual/fr/auto_dialog.jpg" width="718" alt="Le flux automatique"><br><sub>Trois images à partir de cinq fichiers : les trois fichiers de filtres de M 16 forment une seule image.</sub></p>

### 6.1 Choisir les images

- **Image actuelle** : continue avec l'image actuellement ouverte. Les étapes déjà faites restent désactivées.
- **Choisir des fichiers** et **Choisir un dossier** : pour de nouvelles images. Les fichiers qui vont ensemble sont reconnus et affichés comme une seule image. Avec plusieurs images empilées ou plusieurs nuits, vous choisissez de les traiter ensemble ou séparément.
- **Filtre :** vérifiez la colonne de droite. Les fichiers marqués en doré n'indiquent aucun filtre connu, SmartAstro a fait là une supposition.

### 6.2 Régler les étapes

<img src="../img/manual/fr/auto_steps.jpg" align="right" width="458" alt="Régler les étapes">

- **Réglages recommandés** : tout comme SmartAstro le propose.
- **Derniers réglages** : comme au dernier lancement.
- **Favori** : apparaît dès que vous avez choisi un favori.
- **Ouvrir les réglages** : montre toute la liste des étapes. Vous y activez ou désactivez des étapes, choisissez les outils et fixez vos propres valeurs d'un clic sur **Valeurs recommandées**.

Une coche à côté d'un curseur signifie que cette valeur vaut pour toutes les images. Sans coche, elle est mesurée à nouveau pour chaque image. SmartAstro laisse de lui-même les étapes dont une image n'a pas besoin.

<br clear="right">

### 6.3 Choisir la sortie

- **Format, taille et qualité** comme à l'export. Par défaut : JPG en pleine résolution, qualité 100.
- **Dans l'image :** noms des objets, signature et encadré d'informations.
- **En plus :** un fichier FITS, l'image du flux de travail et une image avant/après.
- **Conserver toutes les étapes intermédiaires** : enregistre chaque image comme projet avec tous les instantanés. Vous pouvez ensuite la retravailler à la main.

Les résultats se trouvent dans le dossier **Résultats SmartAstro** à côté de vos images. **Dossier de destination** change l'emplacement. En dessous, SmartAstro estime la durée et l'espace nécessaires.

### 6.4 Pendant le travail

Une liste montre quelle image est en cours, ce qui est terminé et ce qui a été laissé de côté. **Arrêter** arrête après l'étape en cours. À la fin, **Ouvrir le dossier** vous mène directement aux résultats.

### 6.5 Vos propres flux et le favori

<img src="../img/manual/fr/workflow_dialog.jpg" align="right" width="406" alt="Vos propres flux et le favori">

Vous pouvez enregistrer deux choses : le flux de la fenêtre principale (**Flux de travail › Enregistrer le flux de travail**) et les réglages du flux automatique (**Enregistrer le flux automatique**). Les deux se trouvent dans le même dossier, que vous pouvez changer avec **Choisir un dossier**.

Sous **Flux de travail › Gérer les flux de travail**, vous faites de l'un d'eux le **favori** avec **Mettre en favori**. Chaque nouvelle image et le flux automatique démarrent alors avec lui. **Réinitialiser le favori** rétablit le standard, le fichier enregistré est conservé.

<br clear="right">

## 7. Enregistrer les résultats

### 7.1 Exporter

<img src="../img/manual/fr/export_dialog.jpg" align="right" width="478" alt="Exporter">

**Enregistrer le résultat** ou **Ctrl+E** enregistre l'image que vous voyez à ce moment. L'aperçu montre exactement ce qui ira dans le fichier.

- **JPG** est petit et lisible partout, idéal pour partager.
- **PNG** et **TIFF** enregistrent en 16 bits sans perte, pour l'impression ou la retouche.
- **FITS** est destiné aux autres logiciels d'astronomie : avec les coordonnées du ciel et toujours sans inscriptions.
- **Taille** : pleine résolution ou plus petit, par exemple pour les forums, Full HD ou Instagram.
- **Dans l'image** : noms des objets, grille, échelle, signature et encadré d'informations.

Si les étoiles ne sont pas encore revenues dans l'image, SmartAstro le signale avant d'enregistrer.

<br clear="right">

### 7.2 Annoter

<p align="center"><img src="../img/manual/fr/deco_objects.jpg" width="37%" alt="Annoter"> <img src="../img/manual/fr/deco_sign.jpg" width="34%" alt="Annoter"> <img src="../img/manual/fr/deco_info.jpg" width="24%" alt="Annoter"><br><sub>Objets, signature et encadré d'informations</sub></p>

- **Objets :** nomme les nébuleuses, galaxies et amas d'étoiles. Choisissez le style, le nombre, la taille du texte et la couleur. **Carte du ciel (couleur selon le type)** colore selon le type d'objet.
- **Signature :** votre nom ou un logo, avec police, position, taille et opacité.
- **Encadré d'informations :** SmartAstro remplit lui-même le nom, les numéros de catalogue, la distance, l'appareil et la pose. Chaque ligne peut être modifiée ou désactivée. Si l'objet n'est pas reconnu, tapez par exemple M 51 dans le champ **Nom**.

Ces réglages valent pour toutes les sorties et pour le flux automatique. Dans les fenêtres d'export et de fondu, vous les ouvrez avec **Ouvrir les réglages des annotations**.

### 7.3 Image du flux de travail

<img src="../img/manual/fr/poster_dialog.jpg" align="right" width="478" alt="Image du flux de travail">

L'image du flux de travail montre tout le chemin, de l'image empilée au résultat, étape par étape en mosaïque.

- Le titre, la deuxième ligne et votre nom sont libres.
- **Afficher ces étapes** : décochez les étapes que vous ne voulez pas montrer.
- **Afficher le résultat en grand en dessous** : l'image finie en grand sous la mosaïque, au choix avec grille, noms des objets et échelle.
- **Choisir le cadrage dans l'image** : toutes les vignettes montrent alors exactement cette partie. C'est utile pour les petits objets.

<br clear="right">

### 7.4 Avant/après

<img src="../img/manual/fr/beforeafter_dialog.jpg" align="right" width="478" alt="Avant/après">

À gauche l'image empilée, à droite votre résultat, avec la même partie du ciel.

- **Format de l'image** : **16:9** pour le web et Facebook, **1:1** pour Instagram, **4:5** pour Reddit et le téléphone (les images sont alors l'une au-dessus de l'autre) ou l'image entière.
- **Choisir le cadrage dans l'image** : choisir vous-même la zone affichée.
- **Afficher dans l'image après** : noms des objets, signature et encadré d'informations.

<br clear="right">

### 7.5 Processing Clip

<img src="../img/manual/fr/clip_dialog.jpg" align="right" width="478" alt="Processing Clip">

Le Processing Clip montre le traitement dans une courte vidéo. Les étapes se fondent doucement les unes dans les autres.

- **Afficher ces étapes** : au moins deux étapes.
- **Afficher le nom des étapes** : le nom de chaque étape apparaît en bas à gauche de l'image.
- **Durée** : de 6 à 14 secondes.
- **MP4 (vidéo)** : toutes les couleurs, petit fichier, bon pour Reddit, YouTube, Instagram et Facebook.
- **GIF (animation)** : tourne partout en boucle, mais avec moins de couleurs et un fichier bien plus gros.

<br clear="right">

### 7.6 Fondu

<p align="center"><img src="../img/manual/fr/blend_dialog.jpg" width="666" alt="Fondu"><br><sub>Le cœur travaillé de la nébuleuse (A) dans la version plus calme après l'étirement (B), avec une transition en cercle</sub></p>

**Fondu** mélange deux instantanés en une nouvelle image. Vous pouvez ainsi placer un cœur de nébuleuse très travaillé dans un ciel calme, ou faire passer les couleurs naturelles au rendu Hubble.

1. **Images :** choisissez l'image A et l'image B. **Échanger A et B** les échange.
2. **Direction :** la transition vient d'un côté, d'un coin ou forme un cercle autour d'un point.
3. **Transition :** tirez la ligne directement dans l'image ou utilisez les curseurs **Position**, **Bord doux**, **Intensité** et **Équilibre B ↔ A**.
4. **Affichage :** contrôlez le mélange, chaque image seule ou le masque.
5. **Sortie :** enregistrez en JPG, PNG ou TIFF, au choix avec signature et encadré d'informations.

Vos instantanés restent inchangés. Pour continuer à travailler avec le mélange, ramenez-le dans la barre des instantanés avec **Ajouter une image**.

## 8. Réglages et entretien

### 8.1 Outils externes

<img src="../img/manual/fr/tools_dialog.jpg" align="right" width="458" alt="Outils externes">

**Réglages › Programmes externes** montre tous les programmes avec lesquels SmartAstro travaille.

- **Chercher** trouve tout seul un programme installé. Avec **…**, vous choisissez le fichier à la main.
- **Tester** traite une petite image d'essai. Si une coche verte apparaît ensuite, tout fonctionne.
- **Télécharger** ouvre la page de l'éditeur.
- **GraXpert calcule avec :** **Automatique** utilise la carte graphique et passe au processeur en cas de problème. **Carte graphique** fait un nouvel essai après une panne.
- **SyQon :** lancez SyQon Studio une fois et connectez-vous pour qu'il charge ses modèles d'IA.

<br clear="right">

### 8.2 Catalogues pour travailler sans internet

<p align="center"><img src="../img/manual/fr/catalog_dialog.jpg" width="395" alt="Catalogues pour travailler sans internet"></p>

Les deux catalogues sont facultatifs. Sans eux, SmartAstro prend sur internet les données nécessaires à chaque champ.

| Catalogue | Pour quoi | Taille |
|---|---|---|
| **Catalogue d’étoiles** | **Trouver la position** | env. 1,1 Go |
| **Catalogue de spectres** | **Calibration des couleurs** | 20,9 Go en 48 parties |

Le téléchargement se fait en arrière-plan. Vous pouvez l'interrompre et le reprendre plus tard. Pour le catalogue de spectres, chaque partie terminée sert aussitôt. Les fichiers se trouvent dans le dossier de SmartAstro, sous `catalog`.

### 8.3 Langue et mises à jour

<img src="../img/manual/fr/update_dialog.jpg" align="right" width="364" alt="Langue et mises à jour">

SmartAstro parle français, anglais, allemand, espagnol et chinois. La langue se change sous **Réglages › Langue**.

Une fois par jour, SmartAstro cherche au démarrage une nouvelle version et montre ce qui a changé. Pour mettre à jour, remplacez simplement l'ancien EXE par le nouveau. Les projets, les flux de travail et les réglages sont conservés.

<br clear="right">

### 8.4 Projets et espace disque

Un projet contient tous les instantanés en pleine qualité et occupe donc vite un à quatre gigaoctets. **Fichier › Libérer de l'espace** affiche tous les projets du dossier de travail avec leur taille :

- **Supprimer les étapes intermédiaires** : seules la première et la dernière image restent en FITS. Le projet ne peut plus être ouvert ensuite.
- **Supprimer entièrement** : le projet entier part à la corbeille.

Vos images d'origine ne sont jamais touchées. SmartAstro vous prévient au démarrage quand les projets prennent beaucoup de place. Vous pouvez désactiver ce rappel. Le dossier de travail se change avec la **maison** de la barre de titre, par exemple vers un disque plus grand.

### 8.5 Signaler un problème

**Réglages › Signaler un problème** crée un fichier texte avec des informations sur votre PC et le journal du programme. Envoyez-le à l'adresse e-mail affichée et expliquez en quelques mots ce qui s'est passé. Rien n'est envoyé tout seul. Le fichier ne contient ni images, ni nom d'utilisateur, ni noms de vos dossiers. Des noms de fichiers peuvent y figurer, vous pouvez l'ouvrir et le lire avant.

## 9. Aide en cas de problème

| Ce que vous voyez | Ce qui aide |
|---|---|
| **L'image est presque noire.** | C'est normal jusqu'à l'étape **Étirer**. SmartAstro l'éclaircit pour l'affichage, les données restent linéaires. |
| **Le rendu Hubble est passé.** | Il lui faut un filtre bi-bande ou à bande étroite. Vérifiez le filtre à l'étape **Calibration des couleurs**. |
| **Ajouter le Hα est verrouillé.** | L'étape demande deux fichiers de la même galaxie, sans et avec filtre bi-bande. Ouvrez les deux ensemble. |
| **La position n'est pas trouvée.** | Vérifiez la connexion internet ou téléchargez le catalogue d'étoiles. Ne retirez les étoiles qu'ensuite. |
| **Il reste des étoiles après Retirer les étoiles.** | Cochez **Approfondi (plus long)** ou comparez avec un autre outil. |
| **Le ciel est taché ou coloré.** | Activez le SmartMask et réduisez la saturation. Dans Hubble Studio, **Calme** aide. |
| **Les cœurs sont brûlés.** | À l'étape **Étirer**, réduisez le curseur **Luminosité des cœurs**. |
| **Une étape dure très longtemps.** | Sans carte graphique rapide, les outils d'IA calculent sur le processeur. SmartAstro montre l'avancement. **Tester** dans les réglages indique si le programme fonctionne. |
| **Un point jaune dans Hubble Studio.** | Passez la souris dessus et consultez le chapitre 5.3. |
| **SmartAstro s'est arrêté de façon inattendue.** | Relancez-le et cliquez sur **Continuer**. Vos étapes sont toujours là. |

## 10. Raccourcis clavier

| Touches | Fonction | Touches | Fonction |
|---|---|---|---|
| `Ctrl+N` | **Nouveau** | `Ctrl+K` | **Vers la fenêtre de comparaison** |
| `Ctrl+O` | **Ouvrir image(s)** | `Ctrl+B` | **Comparaison A/B** |
| `Ctrl+S` | **Enregistrer le projet** | `Ctrl+0` | **Ajuster** |
| `Ctrl+L` | **Ouvrir un projet** | `Ctrl+1` | **100 %** |
| `Ctrl+Q` | **Quitter** | `Ctrl+Z` | **Annuler la dernière étape** |
| `Ctrl+E` | **Exporter** |  |  |

<p align="center"><img src="../img/manual/common/closing.jpg" width="100%" alt="IC 410"><br><sub>SmartAstro vous souhaite un ciel clair ! Ici, IC 410, les Têtards, traitée avec le flux automatique.</sub></p>

