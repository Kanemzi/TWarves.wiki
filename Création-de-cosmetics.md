Ce guide va vous apprendre à créer des éléments cosmétiques personnalisés pour les nains.

## Éléments modifiables
Dans les premières version du jeu, les seuls éléments à la forme modifiable seront
* Un accessoire sur la tête ou des cheveux
* Un accessoire au niveau des yeux
* Un accessoire au niveau de la bouche ou une barbe

La couleur de ces éléments pourra ou non être définie comme modifiable par le joueur. Le joueur ne pourra porter qu'un élément de chaque type à la fois.

[[images/cosmetics-sample.png]]\
_Un exemple de forme pour chaque type d'élément_

Concernant les autres éléments de l'avatar du joueur, seule la couleur pourra être modifiée et leur forme ne pourra pas être changée. Ces éléments comprennent: La couleur de la peau, la couleur de la chemise, la couleur du pantalon et la couleur des bottes.


## Palette de couleurs
Dans TWarves, tous les assets graphiques doivent respecter une palette de couleur. Cette palette peut être trouvée dans le repository du projet à l'adresse: https://github.com/SimonROZEC/TWarves/tree/master/assets/palette (si vous utilisez Aseprite, il existe une version de la palette prête à être importée)

Pour télécharger une version de la palette, il suffit de se rendre à l'adresse ci-dessus, de sélectionner la version souhaitée et de cliquer sur "_Download_": [[images/download-palette.png]]


## Commencer à dessiner
### Télécharger le template de base
Pour commencer à dessiner vos propres éléments de personnalisation, il vous faut d'abord télécharger l'image de base qui vous donnera les dimensions du personnage ainsi que l'emplacement des yeux et de la bouche.
Cette image peut être trouvée à cette adresse: https://github.com/SimonROZEC/TWarves/blob/master/assets/cosmetics/cosmetics-template.png \
Comme pour la palette de couleurs, il vous suffit de cliquer sur le bouton "_Download_" pour récupérer l'image.

### Se préparer pour dessiner
Commencez par ouvrir le template téléchargé à l'étape précédente avec le logiciel de dessin que vous souhaitez utiliser.

* Si votre logiciel permet la gestion de layers. Créez un nouveau layer sur lequel vous dessinerez votre élément de personnalisation (afin de ne pas altérer le template de base).
* Si votre logiciel ne gère pas les layers vous pouvez dessiner directement sur le template de base mais cela rendra peut être les prochaines étapes plus difficiles.

### Dessiner !
Le template de base étant en nuances de gris, il est préférable lorsque c'est possible d'utiliser des couleurs vives. Par exemple pour les cheveux ou la barbe, je recommande l'utilisation de la couleur #c64524 de la palette. Gardez à l'esprit que de toutes manières, la couleur de ces éléments sera au final choisie par le joueur.
**N'utilisez les nuances de gris que lorsque cela est indispensable (par exemple pour un élément en métal dont la couleur ne pourra pas être modifiée par le joueur).**


## Publiez votre élément de personnalisation
Maintenant que votre asset est terminé, vous allez devoir le publier afin qu'il puisse être évalué et ensuite éventuellement implémenté dans le jeu.
La publication d'assets se passe dans les commentaires d'une issue crée spécialement pour l'occasion à l'adresse suivante : https://github.com/SimonROZEC/TWarves/issues/8

Afin de publier votre élément de personnalisation, il vous suffit de poster un nouveau commentaire en indiquant quelques informations
[[images/asset-comment.png]]


Afin de simplifier la procédure, les messages devront suivre une structure spécifique:
```markdown
### Nom de l'élément de customisation (type*)

- Une capture d'écran de l'élément sur le template de base (cela me permet de bien ancrer l'objet au personnage dans le jeu).
Pour ajouter une capture d'écran, il suffit de la faire glisser dans la zone de message

- Une liste des couleurs (au format #rrggbb) autorisées sous la forme suivante:
`couleur de base` -> `choix 1` `choix 2` `choix 3` ...
- Cette ligne signifie que la "couleur de base" dans l'image pourra être remplacée par l'un des 3 choix par le joueur.\
Une seule couleur par élément peut être remplacée. **Vous ne pouvez pas créer des éléments à 2 couleurs personnalisables avec le système actuel.**

- Une archive .zip contenant **UNIQUEMENT** l'élément de personnalisation au format .png **SANS LE TEMPLATE DE BASE DERRIÈRE**
Encore une fois, il vous suffit de faire glisser l'archive dans la zone de message pour la poster.
```

\* Le type à côté du nom de l'élément peut être soit: **tête** (pour les cheveux ou les accessoires posés sur la tête), **yeux** ou **bouche** (pour les barbes ou les accessoires au niveau de la bouche)

Voici un exemple du résultat:\
[[images/comment-example.png]]\

Ce qui donne au format Markdown:\
[[images/md-examples.png]]\
