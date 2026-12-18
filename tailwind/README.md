# Klivio — Version Tailwind CSS

## Présentation

Cette version de Klivio reprend la structure et le contenu de la version HTML / CSS, avec une intégration réalisée à l'aide de Tailwind CSS.

L'objectif est de découvrir et d'utiliser un framework CSS utilitaire tout en conservant une interface responsive et cohérente avec l'identité visuelle du projet.

## Démonstration

https://charafattou86-hue.github.io/Klivio/tailwind/

## Technologies utilisées

- HTML5
- Tailwind CSS v4
- Tailwind CLI
- CSS personnalisé
- Flexbox et CSS Grid
- Google Fonts : Montserrat
- Font Awesome

## Structure de la page

Cette version reprend les mêmes grandes sections que la version HTML / CSS :

1. Header et navigation.
2. Section Hero.
3. Formations populaires.
4. Formations récentes.
5. Avis clients.
6. Avantages de Klivio.
7. Création de formations.
8. Présentation de la plateforme.
9. Contact.
10. Footer.

## Organisation des fichiers

```text
tailwind/
│
├── index.html
├── input.css
├── style.css
└── README.md
```

Les images et ressources graphiques sont stockées dans le dossier commun :

```text
../assets/images/
```

## Installation

Depuis la racine du projet, installer Tailwind CSS et son interface en ligne de commande :

```bash
npm install tailwindcss @tailwindcss/cli
```

## Compilation du CSS

Depuis la racine du projet :

```bash
npx @tailwindcss/cli -i ./tailwind/input.css -o ./tailwind/style.css
```

Pour lancer le mode surveillance pendant le développement :

```bash
npx @tailwindcss/cli -i ./tailwind/input.css -o ./tailwind/style.css --watch
```

Le fichier `input.css` contient les directives et personnalisations Tailwind.

Le fichier `style.css` correspond au CSS compilé utilisé par la page HTML.

**Important :** GitHub Pages ne compile pas Tailwind CSS. Le fichier `style.css` généré doit donc être présent et à jour dans le dépôt GitHub pour que le site fonctionne correctement après son déploiement.

## Travail réalisé

Cette version m'a permis de travailler sur :

- La découverte et l'utilisation de Tailwind CSS.
- L'utilisation des classes utilitaires.
- La personnalisation du thème et des couleurs.
- La gestion des espacements, dimensions et alignements.
- La création d'interfaces responsive.
- La réutilisation de styles.
- La compilation du CSS avec Tailwind CLI.
- La gestion des ressources graphiques et des chemins relatifs.

## Vérifications

Les points à contrôler avant la livraison sont :

- Le bon fonctionnement de la compilation Tailwind.
- La présence du fichier CSS compilé.
- L'affichage correct sur desktop et mobile.
- Le chargement des images, polices et icônes.
- La cohérence du contenu avec la version HTML / CSS.
- La validité du HTML et l'accessibilité de la page.

## Documentation

- [Documentation officielle Tailwind CSS](https://tailwindcss.com/docs)
- [Documentation HTML — MDN](https://developer.mozilla.org/fr/docs/Web/HTML)
- [Documentation CSS — MDN](https://developer.mozilla.org/fr/docs/Web/CSS)
- [Validateur HTML W3C](https://validator.w3.org/)

---

Projet réalisé dans le cadre de la formation Web@cadémie — Epitech Lille.