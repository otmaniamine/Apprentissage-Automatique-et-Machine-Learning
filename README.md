# Apprentissage Automatique et Machine Learning

Travaux pratiques du module C0, Master SETI, Université Paris-Saclay / INSTN, année 2026-2027.

- **TP1 — K-means**. Notebook, compte rendu PDF et sources LaTeX.
- **TP2 — Régression**. Notebook V2, données du sinus cardinal, compte rendu PDF et sources LaTeX.
- **TP3 — SVM**. Notebook, énoncé, fonction de visualisation fournie, compte rendu PDF et sources LaTeX.

Les comptes rendus se trouvent dans le sous-dossier de chaque TP. Les sources LaTeX se compilent à partir de leur fichier main.tex, en gardant les images à côté.

## Lancer les notebooks

Installer les bibliothèques nécessaires dans l'environnement Jupyter.

~~~sh
pip install numpy matplotlib scipy scikit-learn scikit-image jupyter
~~~

Ouvrir chaque notebook depuis son dossier TP et exécuter les cellules dans l'ordre.

Le notebook du TP1 utilise aussi les fichiers kmeans_6_classes.csv et fruits.jpg. Ils ne sont pas présents dans le dossier source fourni et devront être placés à côté du notebook pour relancer les cellules concernées. Les résultats déjà enregistrés restent consultables.

Le TP2 utilise TP2_Regression_V2.ipynb avec sinc_dim2_input.csv. Le TP3 charge les images digits intégrées à scikit-learn.

Les énoncés et fonctions fournis par les enseignants sont identifiés dans les comptes rendus.
