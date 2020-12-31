## Mettre en ligne les modifications apportées

Après avoir déposé de nouveaux fichiers ou modifié des données ou du texte, il faut 'déployer' le site afin que cela modifie la version du site qui est en ligne. Pour cela, il faut aller dans l'onglet Actions du dossier github Tableau-de-bord-DRIEE (Attention le dossier SECV-PEE.github.io correspond à l'ancienne version du tableau de bord, de Ziwei - ne pas le supprimer, sinon son lien ne marcherait plus et ne ferait plus la redirection vers le nouveau site).

Dans cet onglet Actions, on va trouver deux "workflows":

![](https://github.com/SECV-PEE/Tableau-de-bord-DRIEE/blob/master/wiki/Screenshot%202020-12-31%20at%2004.04.50.png)

Le workflow "Run Python Scripts" ne nécessite aucune action de notre part, il se lance automatiquement dès qu'un fichier est déposé dans le dossier "python_scripts".

Pour déployer notre site, il faudra utiliser le workflow "Deploy". Cliquer dessus, et à droite, cliquer sur le bouton 'Run workflow', puis sur 'Run workflow'.

![](https://github.com/SECV-PEE/Tableau-de-bord-DRIEE/blob/master/wiki/Screenshot%202020-12-31%20at%2004.05.18.png)

Le script va se mettre en marche. On peut désormais le voir en orange dans la liste des workflows.

![](https://github.com/SECV-PEE/Tableau-de-bord-DRIEE/blob/master/wiki/Screenshot%202020-12-31%20at%2004.05.44.png)

Pour suivre l'avancement du workflow, cliquer dessus. On arrive alors sur cette page

![](https://github.com/SECV-PEE/Tableau-de-bord-DRIEE/blob/master/wiki/Screenshot%202020-12-31%20at%2004.06.00.png)

Cliquer sur l'encadré deploy avec la pastille orange (pastille qui correspond à l'avancement du workflow)

![](https://github.com/SECV-PEE/Tableau-de-bord-DRIEE/blob/master/wiki/Screenshot%202020-12-31%20at%2004.06.13.png)

Une fois le déploiement réussi, la pastille devient verte, et le site est en ligne dans quelques secondes !

S'il y a une erreur lors du déploiement, la pastille sera rouge, auquel cas, si vous n'avez personne, me contacter, j'essaierai d'être toujours disponible pour vous aide.

