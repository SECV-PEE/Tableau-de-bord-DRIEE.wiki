## Actualiser les chiffres clés

Pour les chiffres clés, il existe deux fichiers à retenir: sections.json et sectionIntro.json
Ces deux fichiers se trouvent dans le dossier src/components.

### sectionIntro.json

Le fichier sectionIntro.json correspond à la section Chiffres clés du haut de la page (juste en dessous de la section d'Accueil avec les ronds) 

![Cette section](https://github.com/SECV-PEE/Tableau-de-bord-DRIEE/blob/master/wiki/Screenshot%202020-12-31%20at%2002.41.28.png)

Pour modifier un chiffre clé, il suffit de chercher dans le fichier la "section" concernée, et d'y modifier les données: par exemple, si on veut changer le chiffre '54% part des GES émises...' que l'on voit sur le screenshot, on cherche dans le fichier la section "ges", et on modifie l'objet "data3" (puisque c'est le 3e bloc en partant de la gauche). 

Les noms des sections sont assez explicites mais je vous mets la liste ici pour mieux vous retrouver: 
1. conso
1. ges
1. air
1. production
1. precarite
1. batiment
1. transport
1. chaleur
1. enr

C'est aussi dans ce fichier que l'on met le logo correspondant à chaque section: pour chaque section, on a une valeur "img" qui correspond au nom du fichier image, que l'on a placé dans la bonne section Image correspondante (voir [cette page](https://github.com/SECV-PEE/Tableau-de-bord-DRIEE/wiki/Emplacement-des-images) pour tout savoir sur le stockage des images)

### sections.json

Le fichier sections.json correspond quant à lui au bloc de chiffres clés présents au début de chaque section du site, mais il contient aussi les textes présents dans les encadrés oranges, comme _en savoir plus_, ou encore _pour aller plus loin_, et aussi les données des ronds de couleur présents en haut de la page, sous le titre "Le profil énergétique de l'Île-de-France en 5 chiffres, c'est..."

![Ce bloc](https://github.com/SECV-PEE/Tableau-de-bord-DRIEE/blob/master/wiki/Screenshot%202020-12-31%20at%2002.52.33.png)

Pour modifier les chiffres, cela reste le même fonctionnement que pour sectionIntro.json, la seule différence étant qu'il n'y a ici pas de valeur "description", qui correspondait au texte qui s'affiche quand on passe la souris sur les chiffres clés de l'intro (qu'il n'y a pas ici).

Il y a dans ce fichier plus de sections que pour l'intro, alors je remets la liste des noms de chaque section:

1. conso
1. ges
1. air
1. preca
1. bati
1. mobilite
1. chaleur
1. enr
1. terr

Chaque section décrit donc les chiffres clés des encadrés oranges, dans la valeur "datas", mais on y trouve aussi le titre de chaque section, dans la valeur "nom" (attention il s'agit du titre affiché sur le site, voir [cette page](https://github.com/SECV-PEE/Tableau-de-bord-DRIEE/wiki/Changer-les-titres-et-les-textes) pour la modification des textes du site).

Il y a aussi la valeur "intro" qui correspond au texte de l'encadré "De quoi parle-t-on ?" en début de section (pour la section air par exemple).
Et aussi la valeur "outro" qui elle correspond au texte de l'encadré "En savoir plus" en fin de section.

Pour certaines sections (batiment et mobilite), il existe des encadrés oranges statiques toujours présents sur la page, dont les textes sont stockés dans les valeurs "txt" et "txt2" (Pour ces textes, il vaut mieux chercher directement dans le fichier en prenant un bout du texte que l'on veut changer et on sera sûr de modifier le bon).

Enfin, au tout début de ce fichier, on y trouve les valeurs des ronds de couleur de la page d'accueil.

![ces ronds](https://github.com/SECV-PEE/Tableau-de-bord-DRIEE/blob/master/wiki/Screenshot%202020-12-31%20at%2003.07.23.png)

Ils sont organisés selon leur position: les cercles jaunes, qui sont donc placés en haut, sont dans la section "accueil" puis "up", et les deux cercles verts sont dans la section "accueil" puis "down". Le champ "description" correspond au texte qui apparaît quand on passe la souris, et le champ "img" correspond au nom des fichiers images des icônes présents sur chaque cercle (idem que pour les autres champs img, ces images seront stockées comme indiqué sur [la page suivante](https://github.com/SECV-PEE/Tableau-de-bord-DRIEE/wiki/Emplacement-des-images)). Il y a aussi le champ "img_size" sous la forme [x, y], qui donne la largeur et la hauteur de chaque image. Ces deux champs ne seront pas à modifier normalement.