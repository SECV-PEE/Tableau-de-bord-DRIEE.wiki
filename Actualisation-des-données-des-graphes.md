## Actualiser les données des graphes (fichiers excel, ...)
* La plupart des fichiers sont à déposer directement dans les dossiers correspondants, dans le dossier public/data/<page_concernée>/.
Par exemple, pour actualiser les données du graphe Crit'air, on va dans le dossier public/data/page2b_air et on y dépose le csv correspondant.
* Certains fichiers nécessitent de passer par un script python avant d'être utilisés par les graphes. Ceux-ci doivent être déposés dans le dossier python_scripts/DRIEE-tdb-traitement/ correspondant, au même format qu'avant, et les scripts pythons vont se lancer automatiquement après l'upload de ces fichiers. Il s'agit des fichiers suivants: 

### Dans python_scripts/DRIEE-tdb-traitement/Page1_consommation:
1.     AIRPARIF_CONSO.xlsx à enregistrer au format csv (-> AIRPARIF_CONSO.csv)
1.     liste_communes_EPCI.csv

### Dans python_scripts/DRIEE-tdb-traitement/page2_emmission:
1.     liste_communes_EPCI.csv
1.     airparif_emission_GES.xlsx à enregistrer au format csv (-> airparif_emission_GES.csv)

### Dans python_scripts/DRIEE-tdb-traitement/page7_production:
1.     liste_communes_EPCI.csv
1.     production_elec_communale.xlsx à enregistrer au format csv (-> production_elec_communale.csv)


## Attention 🚨

D'une manière générale, il vaut mieux toujours vérifier si le format du nouveau fichier déposé est identique à celui déjà présent, sinon, le code a de grandes chances de ne pas fonctionner. Certains fichiers nécessitaient d'être réorganisés (comme le fichier mobilité_immatriculation.csv pour la section Mobilités dont le format ne permettait pas d'être traité correctement). Pour cela, attention à toujours mettre le même format, ou même (dans le cas de mobilité_immatriculation.csv) de mettre à jour les données dans le fichier csv déjà présent directement (par exemple en copier-coller des nouvelles données dans l'ancien tableau).