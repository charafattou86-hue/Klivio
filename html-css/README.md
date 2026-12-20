# Klivio — Version HTML / CSS

## Présentation

Cette version reproduit la maquette de Klivio avec du HTML5 et du CSS3 natifs, sans framework.

L'objectif est de respecter fidèlement la maquette sur ordinateur et sur mobile, avec un code clair et facile à maintenir.

## Démonstration

https://charafattou86-hue.github.io/Klivio/html-css/

## Technologies utilisées

- HTML5
- CSS3
- Flexbox
- CSS Grid
- Media queries
- Google Fonts : Montserrat
- Font Awesome

## Organisation des fichiers

```text
html-css/
│
├── index.html
├── style.css
└── README.md
```

Les images sont dans le dossier commun `../assets/images/`.

## Organisation du CSS

Le fichier `style.css` est découpé en sections numérotées :

1. Base (variables de couleurs, réglages généraux)
2. Accessibilité
3. Boutons
4. Header
5. Bannière
6. Formations
7. Avis clients
8. Avantages et créateurs
9. À propos
10. Contact
11. Footer
12. Écrans moyens (moins de 1300px)
13. Tablette (moins de 1024px) : menu burger
14. Mobile (moins de 768px)

## Choix techniques

- **Variables CSS** : les couleurs de la maquette (`--bleu-fonce`, `--vert`, `--gris`) sont définies une seule fois dans `:root`.
- **Noms de classes en français** et explicites (`.banniere`, `.carte`, `.prix`, `.footer-haut`…) pour se repérer facilement entre le HTML et le CSS.
- **Flexbox** pour aligner les éléments sur une ligne : header, boutons, footer.
- **CSS Grid** pour les mises en page en colonnes : cartes de formation, avis, sections Avantages et Créateurs, À propos, formulaire.
- **Sections Avantages et Créateurs** : une grille de 2 colonnes et 2 lignes permet de placer l'image à côté du texte sur ordinateur, puis entre le titre et la liste sur mobile, sans changer le HTML.
- **Icônes des listes** : toutes les icônes sont dans une seule image (un sprite). Chaque icône est affichée avec `::before` et `background-position`.
- **Menu burger** : réalisé avec les balises `<details>` et `<summary>`, qui permettent d'ouvrir et fermer le menu sans JavaScript.

## Responsive

- **Plus de 1300px** : mise en page de la maquette desktop
- **Moins de 1300px** : marges réduites, 2 cartes de formation par ligne
- **Moins de 1024px** : menu burger, titres plus petits, sections Avantages, Créateurs et À propos sur une seule colonne
- **Moins de 768px** : mise en page de la maquette mobile, tout sur une colonne

Les images des cartes gardent toujours les mêmes proportions grâce à `aspect-ratio`, quelle que soit la largeur de l'écran.

## Accessibilité

- Balises sémantiques et titres hiérarchisés
- Texte alternatif sur les images
- `aria-label` sur les éléments sans texte visible (recherche, menu burger, réseaux sociaux, champs du formulaire)
- Contour vert visible lors de la navigation au clavier

## Vérifications

- HTML et CSS validés avec le validateur W3C
- Affichage testé de 320px à 1680px de large
- Images, polices et icônes chargées correctement

---

Projet réalisé dans le cadre de la formation Web@cadémie — Epitech Lille.