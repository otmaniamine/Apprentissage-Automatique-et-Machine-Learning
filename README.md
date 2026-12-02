# Apprentissage Automatique et Machine Learning

Travaux pratiques du module C0, Master SETI, Université Paris-Saclay / INSTN, année 2026-2027.

| Dossier | Contenu |
| --- | --- |
| [TP1 - K-means](TP1%20-%20K-means) | Notebook et compte rendu PDF |
| [TP2 - Regression et MLP](TP2%20-%20Regression%20et%20MLP) | Notebook V2, données CSV nécessaires et compte rendu PDF |
| [TP3 - SVM](TP3%20-%20SVM) | Notebook, fonction Python de visualisation et compte rendu PDF |

Chaque compte rendu PDF se trouve directement à côté du notebook.

## Lancer les notebooks

Installer les bibliothèques nécessaires dans l'environnement Jupyter.

~~~sh
pip install numpy matplotlib scipy scikit-learn scikit-image jupyter
~~~

Ouvrir chaque notebook depuis son dossier TP et exécuter les cellules dans l'ordre.

Le notebook du TP1 utilise aussi les fichiers kmeans_6_classes.csv et fruits.jpg. Ils ne sont pas présents dans le dossier source fourni et devront être placés à côté du notebook pour relancer les cellules concernées. Les résultats déjà enregistrés restent consultables.

Le TP2 utilise TP2_Regression_V2.ipynb avec sinc_dim2_input.csv. Le TP3 charge les images digits intégrées à scikit-learn. Sa dernière cellule fonctionne aussi lorsqu'elle est exécutée seule.
