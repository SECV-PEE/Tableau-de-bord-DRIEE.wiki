## Emplacement des images

Chaque section possède un dossier qui lui est propre, appelé sectionNomdelasectionImg, présent dans le dossier public/data. Ce dossier contient toutes les images utilisées dans cette section. Par exemple, pour la section Mobilités, il faut aller dans le dossier public/data/sectionMobiliteImg, et on y retrouvera toutes les images utilisées. Attention, si on veut modifier une image, il faut aussi modifier son nom dans le composant sectionNomdelasection.vue correspondant (par exemple src/components/sectionMobilite.vue). Chaque section charge ses images depuis son dossier d'images attitré, il faut donc bien placer les images si on veut les faire apparaître dans une section).

Pour les logos de l'entête (le logo du ministère par exemple), ils sont placés juste dans le dossier public/data.

Pour les icônes présentes sur les cercles jaunes et verts de la page d'accueil, ils sont dans le dossier public/data/sectionAccueilImg.

Pour les logos présents à gauche des chiffres clés dans la section chiffres clés, ils sont dans le dossier public/data/sectionIntroImg.