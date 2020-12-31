# Pistes d'amélioration du TDB:
> Back-end
* Ajouter un serveur ainsi qu'une base de données SQL dans laquelle toutes les données seront stockées (après traitement par les scripts python [peut-être refaire les scripts pythons pour qu'ils intègrent directement les données dans les tables SQL])
* webpack performance recommendations: 
  You can limit the size of your bundles by using import() or require.ensure to lazy load some parts of your application.
  For more info visit https://webpack.js.org/guides/code-splitting/
* Pour ajouter la possibilité de preview, et simplifier les workflows de déploiement, passer de github pages à Vercel (https://vercel.com/ -> se connecter avec github - repo déjà existant à l'url https://tableau-de-bord-driee.vercel.app/)
* Les scripts js (surtout de la Page1_consommation) sont facilement optimisables, beaucoup de répétition inutile du code, et un problème: quand on sélectionne une EPCI sur la carte, les treemap et pie se mettent bien à jour, mais quand on change d'année (en ayant toujours l'EPCI sélectionnée), les treemap et pie reviennent en vision régionale, et il faut recliquer sur les EPCI pour obtenir les données voulues

> Front-end
* Rendre la page full-responsive (version mobile buggée - app bar)
* Charger les scripts de la page d'une manière plus opti - alléger les traitements dans les scripts js - charger les éléments au fur et à mesure du scroll... (à voir)
* Ajouter une propriété sur tous les éléments de la page pour qu'ils "apparaissent" au fur et à mesure du scroll (https://scrollrevealjs.org/)
* Pour la carte des PCAET - voir page8_pcaet.js - pour la position des nuages, actuellement ils sont placés en fonction de la taille de la "boîte" contenant le SVG path de chaque EPCI (récupérée avec la fonction getBBox() appliquée au path correspondant). L'idéal serait de trouver un moyen de récupérer le 'milieu' d'un Polygon svg, mais si cela n'est vraiment pas possible, il faudrait essayer de sélectionner (manuellement) une commune qui serait centrée dans son EPCI pour chaque EPCI puis récupérer sa BBox() [en ajoutant ces features dans le svg mais sans fill ni stroke - en invisible donc, pas très opti mais je n'ai trouvé que ça] et du coup placer le nuage au milieu de la box de la commune [qui normalement sera toujours contenue dans la box de l'EPCI lol] et le placer à cet endroit. Sinon tout placer manuellement mais très pénible et pas top s'il faudra resize un jour la carte. M'envoyer un mail si besoin d'explications.