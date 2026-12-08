# Comprendre un SMPS – Alimentation à découpage

Application web pédagogique (niveau lycée, 1ère / Terminale) qui explique le fonctionnement d'une alimentation à découpage de type **flyback auto-oscillante** :
redressement → filtrage → découpage → transformation/isolation → redressement secondaire → filtrage → feedback.

## Utilisation

Un seul fichier, sans dépendance : ouvrir `index.html` dans un navigateur.

## Fonctionnalités

- Schéma SVG interactif : chaque composant est cliquable (rôle, analogie, détails).
- Animation en 8 étapes du flux d'énergie (lecture, pause, précédent/suivant, vitesse).
- Mode pas à pas qui met en évidence les composants concernés.
- Mini-oscilloscope avec la forme d'onde de chaque étape.
- Code couleur : côté haute tension en rouge/orange, côté basse tension en bleu/vert, feedback en violet.
- Responsive (ordinateur et tablette), accessible au clavier (Tab/Entrée, Espace, ←/→).

## Avertissement

Le côté primaire d'une alimentation à découpage est relié au secteur et peut rester chargé à plus de 300 V après débranchement. Cette application est uniquement pédagogique.

## En ligne (GitHub Pages)

Le workflow `.github/workflows/pages.yml` publie la page à chaque push sur `main`.
Adresse : https://redatest.github.io/smps-interactif/
