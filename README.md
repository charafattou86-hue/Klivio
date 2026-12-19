# Klivio — Plateforme de formations en ligne

## Présentation du projet

Klivio est une plateforme fictive de formations en ligne sur le développement personnel. Ce projet a été réalisé dans le cadre de ma formation à la Web@cadémie.

L'objectif est d'intégrer la page d'accueil de Klivio à partir d'une maquette graphique, avec une interface responsive, accessible et optimisée.

Deux versions du site ont été développées :
- **HTML / CSS** : intégration fidèle à la maquette, en HTML et CSS natifs.
- **Tailwind CSS** : seconde intégration avec Tailwind CSS et ma propre direction artistique.

Les deux versions ont exactement la même structure HTML et le même contenu. Seul le design change.

## Démonstrations

- Accueil : https://charafattou86-hue.github.io/Klivio/
- Version HTML / CSS : https://charafattou86-hue.github.io/Klivio/html-css/
- Version Tailwind CSS : https://charafattou86-hue.github.io/Klivio/tailwind/

## Contenu de la page

- Header avec logo, navigation, barre de recherche et boutons Connexion / Inscription
- Menu burger sur tablette et mobile
- Bannière avec titre, slogan et bouton
- Formations populaires
- Formations récentes
- Avis clients
- Avantages de Klivio
- Section pour les créateurs de formations
- À propos de Klivio
- Formulaire de contact
- Footer avec liens légaux, coordonnées et réseaux sociaux

**Remarque :** le site est statique. La recherche, la connexion, l'inscription et le formulaire de contact ne sont pas reliés à un serveur.

## Technologies utilisées

### Version HTML / CSS
- HTML5
- CSS3
- Flexbox et CSS Grid
- Media queries

### Version Tailwind
- HTML5
- Tailwind CSS v4
- Tailwind CLI
- Un peu de CSS personnalisé dans `input.css`

### Commun aux deux versions
- Google Fonts : Montserrat
- Font Awesome (icônes des réseaux sociaux)
- Git et GitHub
- GitHub Pages

## Structure du projet

```text
Klivio/
│
├── README.md
├── index.html        (page d'accueil : choix de la version)
├── accueil.css       (style de la page d'accueil)
├── package.json
│
├── assets/
│   └── images/       (images communes aux deux versions)
│
├── html-css/
│   ├── index.html
│   ├── style.css
│   └── README.md
│
└── tailwind/
    ├── index.html
    ├── input.css     (configuration et CSS personnalisé)
    ├── style.css     (CSS généré par Tailwind)
    └── README.md
```

## Installation et lancement

Le projet n'a pas besoin de serveur. Pour voir une version, il suffit d'ouvrir son fichier `index.html` dans un navigateur.

Pour récupérer le projet :

```bash
git clone https://github.com/charafattou86-hue/Klivio.git
```

### Compilation de Tailwind CSS

Installer les dépendances depuis la racine du projet :

```bash
npm install
```

Générer le CSS de la version Tailwind :

```bash
npx @tailwindcss/cli -i ./tailwind/input.css -o ./tailwind/style.css
```

Pour recompiler automatiquement à chaque modification :

```bash
npx @tailwindcss/cli -i ./tailwind/input.css -o ./tailwind/style.css --watch
```

GitHub Pages ne compile pas Tailwind : le fichier `tailwind/style.css` doit donc être à jour dans le dépôt.

## Bonnes pratiques appliquées

### Responsive
- Desktop : mise en page de la maquette (1680px)
- Tablette : menu burger, 2 cartes de formation par ligne
- Mobile : tout sur une colonne (maquette 393px)
- Testé de 320px à 1680px de large, sans défilement horizontal

### Accessibilité
- Balises sémantiques : `header`, `nav`, `main`, `section`, `article`, `footer`
- Titres hiérarchisés : un seul `h1`, puis `h2` et `h3`
- Texte alternatif (`alt`) sur les images, vide pour les images décoratives
- `aria-label` sur les champs du formulaire, la recherche, le menu burger et les réseaux sociaux
- Contour visible sur les éléments quand on navigue au clavier (touche Tab)
- Contrastes de couleurs vérifiés

### SEO
- Balise `<title>` et `<meta name="description">` sur chaque page
- Langue de la page indiquée (`lang="fr"`)
- Structure des titres logique

### Optimisation
- Images redimensionnées à leur taille d'affichage et compressées
- `loading="lazy"` sur les images situées plus bas dans la page
- Icônes regroupées dans une seule image (sprite) pour limiter le nombre de fichiers chargés

### Qualité du code
- HTML et CSS validés avec le validateur du W3C
- Aucun CSS inline
- Code commenté et organisé par sections

## Ce que ce projet m'a appris

- Structurer une page avec du HTML sémantique
- Intégrer une maquette graphique
- Utiliser Flexbox et CSS Grid
- Rendre un site responsive avec les media queries
- Découvrir et utiliser Tailwind CSS
- Prendre en compte l'accessibilité et le SEO
- Optimiser les images
- Utiliser Git, GitHub et GitHub Pages

## Utilisation de l'intelligence artificielle

L'intelligence artificielle a été utilisée ponctuellement comme outil d'accompagnement, notamment pour comprendre certaines notions techniques, obtenir des pistes de résolution lors du débogage et aider à la génération de certaines ressources visuelles.

Les choix d'intégration, les adaptations du code et les ajustements graphiques ont été réalisés dans le cadre du travail sur le projet.

## Ressources utiles

- [Documentation HTML — MDN](https://developer.mozilla.org/fr/docs/Web/HTML)
- [Documentation CSS — MDN](https://developer.mozilla.org/fr/docs/Web/CSS)
- [Documentation Tailwind CSS](https://tailwindcss.com/docs)
- [Validateur HTML W3C](https://validator.w3.org/)
- [Outil d'accessibilité WAVE](https://wave.webaim.org/)

---

Projet réalisé dans le cadre de la formation Web@cadémie — Epitech Lille.