## Modifier un titre de section

Pour modifier le titre d'une section, il faut aller dans le fichier sections.json (src/components/sections.json) et modifier la valeur du champ "nom" de la section considérée. 

## Modifier du texte dans la barre de navigation

Pour modifier le nom d'un onglet par exemple, il faut aller dans le fichier Appbar.vue (src/components/Appbar.vue) et rechercher avec ctrl+f le texte à modifier, puis le modifier tout simplement.

## Modifier les descriptions des chiffres clés

Pour les chiffres clés de la page d'accueil, les descriptions qui s'affichent dans l'encadré bleu quand on passe la souris sont stockées dans le fichier sections.json (src/components/sections.json). Voir [cette page](https://github.com/SECV-PEE/Tableau-de-bord-DRIEE/wiki/Actualisation-des-chiffres-cl%C3%A9s) pour tout ce qui est actualisation des données relatives aux chiffres clés de l'ensemble du tableau de bord.

## Modifier les textes des encadrés "En savoir plus", "De quoi parle-t-on", ou les encadrés de texte oranges des sections batiment et mobilités

Pour ces encadrés oranges, ils sont tous stockés dans le fichier sections.json. Tout est expliqué dans [cette page](https://github.com/SECV-PEE/Tableau-de-bord-DRIEE/wiki/Actualisation-des-chiffres-cl%C3%A9s). Attention, ces textes utilisent la mise en page html (pour en apprendre les secrets, voir [cette page](https://fr.w3docs.com/apprendre-html/mise-en-forme-html.html) pour la mise en forme en gras ou autre et [cette page](http://formation.upyupy.fr/html-xhtml/mise-en-page/) pour les listes et l'emplacement centré).

## Modifier tout autre type de texte

Tous les autres textes sont présents dans les fichiers .vue de la section à modifier. Ces fichiers section***.vue sont dans le dossier src/components, et il suffit de faire un ctrl+f pour trouver le texte à modifier. 
Par exemple, si je veux modifier le titre des camemberts "Répartition des émissions par secteur" dans la section Qualité de l'air:
Je vais dans le dossier src->components, je trouve la section correspondante (ici, sectionAir.vue), et je recherche l'emplacement du texte avec ctrl+f.

## Modifier un lien

Pour modifier un lien, il faut aller dans le fichier .vue de la section correspondante, rechercher l'emplacement du lien par son texte (par exemple, "Source: CGDD") et modifier la valeur du champ "href" de l'élément.

## Modifier une légende

Pour modifier la légende d'un graphe, cela devient un peu plus délicat. Il faut trouver le texte à modifier dans le script js correspondant (public/data/pageX_nomdelapage) mais cela peut donner des mauvais résultats car la taille des légendes est codée dans le script. Faire donc très attention pour ce genre de manip.

## Ajouter un encadré "En savoir plus"

Pour ajouter un encadré _En savoir plus_, notamment pour la section Précarité, et en dessous de la carte des PCAET dans la section territoire, il faut remplir la valeur du champ "outro" (ou outro2 pour la carte des pcaet) dans le fichier sections.json, mais aussi décommenter le gros commentaire dans le fichier sectionPreca ou sectionTerritoire : 

### on remplit le champ outro en insérant le texte entre les guillemets vides
![](https://github.com/SECV-PEE/Tableau-de-bord-DRIEE/blob/master/wiki/Screenshot%202020-12-31%20at%2003.54.24.png)

### puis on décommente le texte ici en vert en effaçant les <!-- et --> du début et de la fin
![](https://github.com/SECV-PEE/Tableau-de-bord-DRIEE/blob/master/wiki/Screenshot%202020-12-31%20at%2003.54.06.png)