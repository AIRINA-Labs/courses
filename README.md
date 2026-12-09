# AIRINA Labs — Cours

Catalogue des cours AIRINA Labs, en deux pistes :

- **Académique** — mathématiques pures (algèbre, analyse, topologie, géométrie, mesure, probabilités, dynamiques).
- **Appliquée** — intelligence artificielle, science des données, statistique, optimisation, MLOps, finance quantitative.

Enseigné par [Prof. Yaé Ulrich Gaba](https://gabayae.github.io/). Hébergé par [AIRINA Labs](https://airina-labs.github.io/AIRINA-Labs/).

## Site en ligne

<https://airina-labs.github.io/courses/>

## Structure

```
.
├── index.html         Catalogue — point d'entrée
├── academic/          Piste académique (22 cours)
└── applied/           Piste appliquée (20 cours)
```

Chaque sous-dossier `academic/<cours>/` et `applied/<cours>/` contient les notes, exercices et ressources du cours concerné.

## Développement local

Site HTML statique sans build (fichier `.nojekyll` désactive la reconstruction Jekyll). Pour prévisualiser :

```bash
python -m http.server 8000
# ou
npx serve .
```

## Licence

Code du site : MIT. Contenu pédagogique : CC BY 4.0 (sauf mention contraire par cours).
