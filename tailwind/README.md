# Klivio — Version Tailwind CSS

## Présentation

Cette version reprend exactement la même structure HTML et le même contenu que la version HTML / CSS, mais avec Tailwind CSS et une direction artistique différente.

## Démonstration

https://charafattou86-hue.github.io/Klivio/tailwind/

## Direction artistique

Pour cette version, j'ai choisi une ambiance plus élégante, avec des tons chauds :
- **Brun foncé** (`navy` : #302B26) pour le header, les sections sombres et le footer
- **Doré** (`gold` : #B99A65) pour les boutons, les accents et la section Créateurs
- **Crème** (`cream` : #F4F0E8) pour les fonds clairs
- Un logo et des icônes dorés, et des visuels sombres pour les cartes de formation

## Technologies utilisées

- HTML5
- Tailwind CSS v4
- Tailwind CLI
- CSS personnalisé dans `input.css`
- Google Fonts : Montserrat
- Font Awesome

## Organisation des fichiers

```text
tailwind/
│
├── index.html
├── input.css     (configuration et CSS personnalisé)
├── style.css     (CSS généré par Tailwind, utilisé par la page)
└── README.md
```

Les images sont dans le dossier commun `../assets/images/`.

## Configuration de Tailwind

Le projet utilise **Tailwind CSS v4**. Dans cette version, il n'y a plus de fichier `tailwind.config.js` : la configuration se fait directement dans `input.css`, avec le bloc `@theme`.

C'est là que sont définies :
- la police du site (Montserrat) ;
- les couleurs personnalisées : `navy`, `gold` et `cream`.

Ces couleurs s'utilisent ensuite dans les classes, par exemple `bg-navy`, `text-gold` ou `bg-cream`.

## Organisation de `input.css`

- **`@theme`** : les couleurs et la police
- **`@layer base`** : les réglages généraux (espacement des lettres, contour au clavier)
- **`@layer components`** : le CSS en plus, seulement quand les classes Tailwind auraient été illisibles :
  - la bannière (dégradé + photo différente sur mobile) ;
  - la bande en dégradé en haut du footer ;
  - les listes avec icônes, regroupées avec `@apply` pour éviter de répéter les mêmes classes sur chaque ligne.

## Utilisation des classes Tailwind

- Dans Tailwind, **1 unité = 4px** : `mt-6` = 24px, `px-24` = 96px, `h-52` = 208px.
- Les valeurs entre crochets servent pour les mesures exactes de la maquette : `w-[130px]`, `h-[450px]`, `text-[15px]`.

## Responsive

- **Sans préfixe** : ordinateur
- **`max-xl:`** (moins de 1280px) : marges du menu réduites, 2 cartes de formation par ligne
- **`max-lg:`** (moins de 1024px) : menu burger, titres plus petits, sections Avantages, Créateurs et À propos sur une seule colonne
- **`max-md:`** (moins de 768px) : mobile, tout sur une colonne

Les images des cartes gardent toujours les mêmes proportions grâce à la classe `aspect-3/2`, quelle que soit la largeur de l'écran.
## Installation

Depuis la racine du projet :

```bash
npm install
```

## Compilation du CSS

Depuis la racine du projet :

```bash
npx @tailwindcss/cli -i ./tailwind/input.css -o ./tailwind/style.css
```

Pour recompiler automatiquement pendant le développement :

```bash
npx @tailwindcss/cli -i ./tailwind/input.css -o ./tailwind/style.css --watch
```

**Important :** GitHub Pages ne compile pas Tailwind CSS. Il faut donc recompiler avant chaque commit pour que `style.css` soit à jour dans le dépôt.

## Vérifications

- HTML validé avec le validateur W3C
- Même structure HTML que la version HTML / CSS
- Affichage testé de 320px à 1680px de large
- Images, polices et icônes chargées correctement

---

Projet réalisé dans le cadre de la formation Web@cadémie — Epitech Lille.