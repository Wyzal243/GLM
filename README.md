<img src="images/umons_logo.png" width="30%" height="30%" > <img src="https://moodle.umons.ac.be/pluginfile.php/55972/coursecat/description/FS.png" width="20%" height="20%" align="right">

<div align="center">

# Modèles linéaires généralisés

![UE](https://img.shields.io/badge/UE-US--B3--SCBIOC--940--C_:_Bio--informatique%20et%20sciences%20des%20données%20II-green.svg)  
![AA](https://img.shields.io/badge/AA-S--BIOG--937_:_Sciences_des_données_--_Modélisation-green.svg)  
![titulaire](https://img.shields.io/badge/Titulaire-Raphaël%20Conotte-informational.svg)  
![classe](https://img.shields.io/badge/Classe-Semi--dirigé-red.svg)
![type](https://img.shields.io/badge/Type-Travail%20individuel-orange.svg)
![section](https://img.shields.io/badge/Section-BAB3_Biologie-yellow.svg) 
![année](https://img.shields.io/badge/Année-2026--2027-yellowgreen.svg)  

</div>


# Objectifs

- Utiliser les modèles linéaires généralisés pour répondre à un problème scientifique.

## Modèle 1

Le jeu de données `ovocyte.csv` (sous-dossier `data/`) porte sur la maturation d'ovocytes de souris. Le blocage de maturation de ces ovocytes se fait à l'aide de différentes concentrations connues d'hypoxanthine entre 0 et 4 mM. vg correspond au dénombrement d'ovocytes bloqués en prophase I (vésicule germinale VG) et tot et le nombre total d'ovocytes dénombrés.

### Consignes

Au sein du fichier `ovocyte.qmd` qui se trouve dans le dossier `docs/`, réalisez et interprétez le modèle linéaire généralisé demandé.

## Modèle 2

### Introduction 

Ce jeu de données a été créée pour tester la présence de la bactérie *H. influenzae* chez les enfants avec une otite moyenne dans les territoire nordique de l’Australie. Dr A. Leach a testé les effets d’un médicament sur 50 enfants ayant des antécédents d’otite moyenne dans le Territoire du Nord de l’Australie. Les enfants ont été choisis aléatoirement pour recevoir le médicament ou un placebo. La présence de H. influenzae a été contrôlée aux semaines 0, 2, 4, 6 et 11. 30 de ces contrôles étaient manquants et ne sont pas inclus dans ce jeu de données.

### Consignes

Avec le jeu de données `bacteria` (provenant du package {MASS}), modélisez la présence de *H. influenzae* (`y`) en relation avec le traitement (`trt`) et la semaine du test (`week`). Commençez avec le modèle complet (dossier `bacteria.qmd` dans le sous-dossier `docs/` ), puis réduisez-le pour obtenir le modèle le plus parcimonieux.
