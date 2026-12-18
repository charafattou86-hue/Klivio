# Klivio — Plateforme de formations en ligne

## Présentation du projet

Klivio est une plateforme fictive dédiée aux formations en ligne et au développement personnel. Ce projet a été réalisé dans le cadre de ma formation à la Web@cadémie.

L'objectif est de concevoir et d'intégrer une page d'accueil moderne, intuitive et responsive, en respectant une maquette graphique et les consignes du projet.

Deux versions du site ont été développées :
- **HTML / CSS** : intégration avec les technologies natives.
- **Tailwind CSS** : seconde intégration utilisant le framework Tailwind CSS.

## Démonstrations
- Accueil : https://charafattou86-hue.github.io/Klivio/ 
- Version HTML / CSS : https://charafattou86-hue.github.io/Klivio/html-css/
- Version Tailwind CSS : https://charafattou86-hue.github.io/Klivio/tailwind/

## Fonctionnalités et contenu

La page d'accueil comprend plusieurs sections :

- Navigation principale avec recherche et accès aux espaces de connexion et d'inscription.
- Présentation de la plateforme avec une section Hero.
- Présentation des formations populaires.
- Présentation des formations récentes.
- Avis et témoignages des utilisateurs.
- Mise en avant des avantages de Klivio.
- Section destinée aux créateurs de formations.
- Présentation de la plateforme.
- Section de contact.
- Pied de page avec les informations complémentaires.

Les deux versions reprennent la même structure générale et le même contenu, avec des approches techniques et graphiques adaptées à chaque intégration.

**Remarque :** le projet est un site statique. Les éléments visuels tels que la recherche, la connexion, l'inscription et les formulaires ne sont pas reliés à un système backend.

## Technologies utilisées

### Version HTML / CSS
- HTML5
- CSS3
- Flexbox
- CSS Grid
- Media Queries

### Version Tailwind
- HTML5
- Tailwind CSS v4
- Tailwind CLI
- CSS personnalisé

### Ressources communes
- Google Fonts : Montserrat
- Font Awesome
- Images et ressources graphiques du projet
- Git et GitHub
- GitHub Pages

## Structure du projet

```text
Klivio/
│
├── README.md
│
├── assets/
│   └── images/
│
├── html-css/
│   ├── index.html
│   ├── style.css
│   └── README.md
│
└── tailwind/
    ├── index.html
    ├── input.css
    ├── style.css
    └── README.md
```

## Installation et lancement

Le projet ne nécessite pas de serveur backend.

Il est possible de consulter chaque version en ouvrant directement son fichier `index.html` dans un navigateur.

Pour travailler sur le projet, il suffit de cloner le dépôt :

```bash
git clone https://github.com/charafattou86-hue/Klivio.git
```

Puis d'ouvrir le dossier dans un éditeur de code.

### Compilation de Tailwind CSS

Depuis la racine du projet :

```bash
npx @tailwindcss/cli -i ./tailwind/input.css -o ./tailwind/style.css
```

Pour lancer la compilation automatique pendant le développement :

```bash
npx @tailwindcss/cli -i ./tailwind/input.css -o ./tailwind/style.css --watch
```

Le fichier `tailwind/style.css` doit être présent dans le dépôt afin que la version Tailwind fonctionne correctement sur GitHub Pages.

## Objectifs pédagogiques

Ce projet m'a permis de travailler sur :

- La structure et la sémantique HTML5.
- L'intégration d'une maquette graphique.
- La mise en page avec Flexbox et CSS Grid.
- Le responsive design pour les écrans desktop et mobile.
- L'utilisation de Tailwind CSS.
- L'organisation des fichiers et des ressources.
- L'utilisation de Git et GitHub.
- La résolution de problèmes d'intégration et de compatibilité.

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