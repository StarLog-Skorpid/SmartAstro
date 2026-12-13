# SmartAstro

**Transformez pas à pas les images empilées de votre télescope intelligent en astrophotos finies, en un seul clic si vous le souhaitez. Un programme Windows gratuit.**

[Téléchargement (Releases)](../../releases/latest) · [Soutien sur Ko-fi](https://ko-fi.com/skorpid) · Contact : starlog.developer@gmail.com

🌐 [English](README.md) · [Deutsch](README.de.md) · **Français** · [Español](README.es.md) · [中文](README.zh-CN.md)

![Galaxie d'Andromède traitée avec SmartAstro](images/m31_andromeda.jpg)
*Galaxie d'Andromède (M31), DWARF 3, 3 h 07 min de pose. Le nom de l'objet et ses données sont ajoutés par SmartAstro si vous le souhaitez.*

---

## À quoi sert SmartAstro ?

Les télescopes intelligents comme le ZWO Seestar ou le DWARF livrent une image empilée après une nuit sous les étoiles. Elle contient bien plus que ce que montre le petit aperçu sur le téléphone, mais pour l'en sortir, il faut d'habitude apprendre de gros logiciels d'astrophoto aux centaines de fonctions.

SmartAstro vous guide dans un ordre fixe et logique. Vous ouvrez votre fichier empilé, et le programme vous mène du nettoyage jusqu'à l'image finale. Chaque étape mesure votre image et propose ses propres valeurs : la plupart du temps, un clic sur **Appliquer** suffit. Pour plus de contrôle, tous les curseurs sont là, chaque étape peut être comparée, annulée ou passée, et l'ordre peut être modifié.

Peu de temps ? Le **flux automatique** traite seul une image ou un dossier entier avec les valeurs recommandées.

## L'interface

![Fenêtre principale de SmartAstro](images/ui_main.jpg)
*Fenêtre principale : à gauche les phases avec leurs étapes et options, au centre l'image, à droite un instantané de chaque étape. Ici, un recadrage a été ouvert dans sa propre fenêtre de comparaison.*

![Nébuleuse de la Rosette avant et après](images/rosette_before_after.jpg)
*Nébuleuse de la Rosette (NGC 2237) : à gauche l'empilement du télescope, à droite les mêmes données après SmartAstro. 2 h 30 min de pose.*

## Que sait faire SmartAstro ?

**Préparer** (données linéaires)
- **SmartCrop** trouve et retire seul les bords irréguliers d'un empilement, avec rotation et formats d'image
- **Trouver la position** (plate solving) avec son propre solveur, sans autre programme
- **Retirer les pixels chauds**, avec des seuils mesurés automatiquement
- **Retirer le gradient** avec **SmartGradient**, ma propre méthode qui sait où se trouvent galaxies et nébuleuses dans le ciel, ou avec GraXpert. « Comparer les deux » les montre côte à côte.
- **Neutraliser le fond**

**Calibrer**
- **Calibration des couleurs** d'après les couleurs d'étoiles mesurées du catalogue Gaia, avec les courbes de capteur et de filtre des télescopes intelligents courants
- **Retirer la dominante verte**, dont la force est mesurée sur votre image

**Clarifier**
- **Netteté**, **réduction du bruit** et **retrait des étoiles** avec les programmes installés ou les méthodes propres de SmartAstro
- **Tout comparer** lance chaque outil installé avec ses valeurs recommandées et montre les résultats côte à côte

**Étirer, couleur et affiner**
- **Étirement avec SmartMask** : la luminosité est étirée selon l'objet, différemment pour les galaxies et nébuleuses faibles et pour les nébuleuses en émission brillantes
- **Courbes**, **saturation**, **décalage de couleur** et un **look Hubble** pour les données duo-bande et bande étroite
- **Contraste local**, **retirer le voile**, **transparence de la nébuleuse**
- **Réduction fine du bruit** avec des modèles d'IA intégrés
- **Retour des étoiles**, avec leur propre taille et luminosité

**Sortie**
- Export en **JPG**, **PNG (16 bits)**, **TIFF (16 bits)** ou **FITS (32 bits)**
- **Image avant / après** et **image du flux de travail** avec toutes les étapes, prêtes à partager
- Noms d'objets, grille de coordonnées, échelle et encadré d'informations peuvent être dessinés dans l'image

**Partout**
- Un **instantané** après chaque étape, **comparaison A/B**, **fenêtres de comparaison** séparées avec zoom lié
- **Flux automatique** pour une image, plusieurs fichiers ou des dossiers entiers. Les fichiers de filtres qui vont ensemble deviennent une seule image.
- Enregistrez vos propres **flux de travail** et choisissez un favori
- Fonctionne **hors ligne**. Seules la recherche de position et la calibration des couleurs ont besoin d'Internet.
- Interface en **anglais, allemand, français, espagnol et chinois**

## Pourquoi SmartAstro ?

| Méthode habituelle | Avec SmartAstro |
|---|---|
| Plusieurs programmes, chacun avec sa propre prise en main | Un programme, un chemin clair de l'empilement à l'export |
| Il faut savoir quelle étape vient quand | Six phases dans un ordre logique, chaque étape expliquée |
| Des valeurs au jugé | Chaque étape mesure votre image et propose ses valeurs |
| On ne voit qu'à la fin si une étape a nui | Instantané après chaque étape, comparaison A/B, annulation |
| Essayer plusieurs outils prend une éternité | « Tout comparer » : chaque outil avec ses meilleures valeurs côte à côte |
| Chaque image à la main | Flux automatique pour un dossier entier |

## Utilisation

1. **Ouvrez** votre image empilée (FITS, TIFF, PNG ou JPG). Plusieurs fichiers de filtres du même objet peuvent être ouverts ensemble.
2. Parcourez les phases **Préparer → Calibrer → Clarifier → Étirer → Couleur → Affiner**. À chaque étape, cliquez sur **Appliquer**, ou sur **Passer** si votre image n'en a pas besoin.
3. Pas satisfait d'une étape ? Modifiez le curseur et relancez-la, ou cliquez sur un instantané précédent pour revenir en arrière.
4. Cliquez sur **Enregistrer le résultat** en haut à droite, ou utilisez le menu **Sortie** pour les images avant/après et du flux de travail.

Ou cliquez sur **✦ Flux automatique** dans la barre de menus, choisissez des fichiers ou un dossier, et laissez SmartAstro tout faire.

## Programmes complémentaires recommandés

SmartAstro fonctionne seul. Si l'un des programmes suivants est installé, SmartAstro le trouve au premier démarrage et le propose comme outil supplémentaire dans les étapes concernées (**Réglages → Programmes externes**) :

| Programme | Utilisé pour | Prix |
|---|---|---|
| [GraXpert](https://github.com/Steffenhir/GraXpert/releases) | Retirer le gradient, réduire le bruit, netteté | gratuit |
| [RC Astro](https://www.rc-astro.com) (BlurXTerminator, NoiseXTerminator, StarXTerminator) | Netteté, réduction du bruit, retrait des étoiles | payant |
| [Cosmic Clarity](https://www.setiastro.com/cosmic-clarity) | Netteté, réduction du bruit | gratuit |
| [StarNet](https://www.starnetastro.com) | Retrait des étoiles | gratuit |

Ces programmes ne font pas partie de SmartAstro et ne sont pas fournis. Leurs propres licences s'appliquent.

## Configuration requise

- **Windows 10 ou 11, 64 bits**
- **Mémoire :** 16 Go recommandés
- **Écran :** 1600 × 900 ou plus recommandé
- **Entrée :** images empilées d'un télescope intelligent ou de toute autre caméra : RVB, duo-bande, double duo-bande ou fichiers de filtres séparés
- **Internet :** uniquement pour trouver la position et pour la calibration des couleurs

## Installation

1. Téléchargez la dernière version sous [Releases](../../releases/latest)
2. Lancez `SmartAstro.exe`. Aucune installation nécessaire.
3. Au premier démarrage, choisissez votre langue. SmartAstro cherche ensuite seul les programmes complémentaires.

> Windows affiche parfois un avertissement SmartScreen pour les nouveaux programmes. « Informations complémentaires → Exécuter quand même » lance SmartAstro.

SmartAstro vérifie tous les quelques jours si une nouvelle version est disponible. Sous **Réglages → Rechercher des mises à jour**, vous pouvez vérifier à tout moment.

## Licence

SmartAstro est **gratuit**, mais **pas open source**. Tous les droits appartiennent à Benjamin Bender. Le programme publié peut être utilisé gratuitement pour un usage personnel et non commercial. Copier, modifier, redistribuer ou vendre le programme ou son code n'est pas autorisé sans ma permission. Détails : [LICENSE.txt](LICENSE.txt). Composants de tiers utilisés : [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Les images que vous créez avec SmartAstro vous appartiennent.

## Soutien et contact

Ce programme représente d'innombrables soirées et week-ends et beaucoup de mon propre argent. Si SmartAstro vous aide pour vos images, je serais heureux de votre soutien pour ce projet et mes autres projets :

[![Support me on Ko-fi](images/kofi.png)](https://ko-fi.com/skorpid)

Retours, idées et rapports de bugs : **starlog.developer@gmail.com** ou sous forme d'[issue](../../issues) ici sur GitHub.

Également de moi : [Quick Hubble Creator (QHC)](https://github.com/StarLog-Skorpid/Quick-Hubble-Creator---QHC), des données en bande étroite au look Hubble.

*SmartAstro, par Benjamin Bender*
