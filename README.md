# Portfolio – Célian

Portfolio personnel réalisé en **HTML** et **CSS** dans le cadre de ma formation en BTS.
Ce site me permet de me présenter, de montrer mon parcours et de regrouper les TP que j’ai réalisés en cours. Il me sert aussi de support pour ma recherche d’alternance.

---

## Sommaire

- [Pages du site](#pages-du-site)
- [Projets présentés](#projets-présentés)
- [Technologies utilisées](#technologies-utilisées)
- [Structure du projet](#structure-du-projet)
- [Lancer le projet](#lancer-le-projet)
- [Ce que j’ai appris](#ce-que-jai-appris)
- [Améliorations prévues](#améliorations-prévues)
- [Auteur](#auteur)

---

## Pages du site

Le site contient **4 pages** reliées par un menu de navigation identique en haut de chaque page, avec des icônes Font Awesome.

### Accueil (`index.html`)
Page d’arrivée du portfolio. Elle contient un message de bienvenue, une courte présentation de moi et la liste de mes objectifs, comme trouver une alternance et progresser en programmation.

### CV (`cv.html`)
Page qui reprend mon parcours sous forme de blocs :
- mes motivations
- mes expériences professionnelles (stages)
- mes formations
- un tableau de mes compétences avec mon niveau pour chacune
- mes informations personnelles

### Réalisations (`realisations.html`)
Page qui présente mes TP sous forme de cartes affichées sur deux colonnes. Chaque carte contient un titre, une image ou une vidéo, et une description du projet.

### Contact (`contact.html`)
Page avec un formulaire de contact contenant les champs nom, prénom, adresse e-mail et un menu déroulant pour choisir le type de demande. Les champs obligatoires sont vérifiés avant l’envoi grâce à l’attribut `required`, et un bouton permet d’effacer le formulaire.

---

## Projets présentés

| Projet | Description | Technologies |
|--------|-------------|--------------|
| **Projet Cartes** | Modifier une page web à des endroits précis en suivant des consignes | HTML, CSS |
| **Carte-hero collection** | Mise en forme d’une collection de cartes de héros | HTML, CSS |
| **Centrer une image** | Mettre en forme et centrer une image sur une page | HTML, CSS |
| **Tuto install Python** | Vidéo réalisée en groupe pour expliquer comment installer Python sur Windows et l’ajouter au PATH | Python, montage vidéo |

---

## Technologies utilisées

- **HTML5** : structure des pages (`header`, `main`, `section`, `article`, `table`, `form`…)
- **CSS3** : mise en forme, couleurs, bordures, ombres et mise en page avec **Flexbox**
- **Font Awesome** : icônes du menu
- **Google Fonts** : police **Poppins**
- **VS Code** : éditeur de code utilisé pour le projet

---

## Structure du projet

```
portfolio/
├── index.html
├── cv.html
├── realisations.html
├── contact.html
├── README.md
├── css/
│   ├── style-index.css
│   ├── style-cv.css
│   ├── style-realisation.css
│   └── style-contact.css
├── img/
│   ├── tp-01.png
│   ├── tp-02.png
│   ├── tp-03.png
│   └── (image de fond)
└── tp/
    └── tp-04/
        └── Video tuto python.mp4
```

Chaque page a son propre fichier CSS dans le dossier `css`, les images sont rangées dans `img` et la vidéo dans `tp`.

---

## Lancer le projet

1. Télécharger le projet (bouton **Code → Download ZIP** sur GitHub) ou le cloner :
   ```
   git clone https://github.com/VOTRE-PSEUDO/portfolio.git
   ```
2. Ouvrir le dossier du projet.
3. Double-cliquer sur `index.html` pour l’ouvrir dans un navigateur.

Avec VS Code, on peut aussi faire un clic droit sur `index.html` puis **Open with Live Server** pour voir les modifications en direct.

> Une connexion internet est nécessaire pour afficher les icônes et la police Poppins.

---

## Ce que j’ai appris

En réalisant ce portfolio, j’ai appris à :
- structurer plusieurs pages HTML et les relier entre elles avec un menu
- utiliser Flexbox pour aligner des éléments
- créer un tableau et un formulaire en HTML
- ajouter des images, une vidéo, des icônes et une police externe
- organiser mes fichiers dans des dossiers séparés

---

## Améliorations prévues

- Rendre le formulaire de contact fonctionnel pour recevoir les messages par e-mail
- Ajouter un champ « Message » dans le formulaire
- Adapter le site aux téléphones (responsive)
- Regrouper le CSS commun à toutes les pages dans un seul fichier
- Ajouter de nouveaux projets au fil de ma formation

---

## Auteur

**Célian** – Étudiant en BTS
Pour me contacter, rendez-vous sur la page **Contact** du portfolio.