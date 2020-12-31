# Comment actualiser les données des graphes (fichiers excel, ...)
* La plupart des fichiers sont à déposer directement dans les dossiers correspondants, dans le dossier public/data/<page_concernée>/.
Par exemple, pour actualiser les données du graphe Crit'air, on va dans le dossier public/data/page2b_air et on y dépose le csv correspondant.
[Voir illustration ici](https://github.com/SECV-PEE/Tableau-de-bord-DRIEE/wiki/Illustration)
* Certains fichiers nécessitent de passer par un script python avant d'être utilisés par les graphes. Ceux-ci doivent être déposés dans le dossier python_scripts/DRIEE-tdb-traitement/ correspondant, au même format qu'avant, et les scripts pythons vont se lancer automatiquement après l'upload de ces fichiers. Il s'agit des fichiers suivants: 

Dans python_scripts/DRIEE-tdb-traitement/Page1_consommation:
    1. AIRPARIF_CONSO.xlsx à enregistrer au format csv (-> AIRPARIF_CONSO.csv)
    2. liste_communes_EPCI.csv

Dans python_scripts/DRIEE-tdb-traitement/page2_emmission:
    3. liste_communes_EPCI.csv
    4. airparif_emission_GES.xlsx à enregistrer au format csv (-> airparif_emission_GES.csv)

Dans python_scripts/DRIEE-tdb-traitement/page7_production:
    5.liste_communes_EPCI.csv
    6. production_elec_communale.xlsx à enregistrer au format csv (-> production_elec_communale.csv)