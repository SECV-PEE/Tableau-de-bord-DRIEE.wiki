# Pistes d'amélioration du TDB:
> Back-end
* Ajouter un serveur ainsi qu'une base de données SQL dans laquelle toutes les données seront stockées (après traitement par les scripts python [peut-être refaire les scripts pythons pour qu'ils intègrent directement les données dans les tables SQL])
* webpack performance recommendations: 
  You can limit the size of your bundles by using import() or require.ensure to lazy load some parts of your application.
  For more info visit https://webpack.js.org/guides/code-splitting/

> Front-end
* Rendre la page full-responsive (version mobile buggée - app bar)
* Charger les scripts de la page d'une manière plus opti - alléger les traitements dans les scripts js - charger les éléments au fur et à mesure du scroll... (à voir)
* Ajouter une propriété sur tous les éléments de la page pour qu'ils "apparaissent" au fur et à mesure du scroll (https://scrollrevealjs.org/)