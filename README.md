# Learn Bulgare

Application web pour apprendre les bases du bulgare avec des cours, des flashcards et des quiz. L'interface est disponible en français et en anglais.

**Site en ligne :** [learn-bulgare.vercel.app](https://learn-bulgare.vercel.app)

## Contenu

- **Cours** : conjugaison, nombres, négation, conditionnel, pronoms possessifs, adjectifs qualificatifs, masculin et féminin.
- **Flashcards** : alphabet, pronoms, mots courants, verbes courants, mots interrogatifs, nombres de 1 à 20.
- **Quiz** : phonétique de l'alphabet, verbes courants, mots interrogatifs, verbes d'indication, avec un score.

La langue choisie est conservée dans le navigateur.

## Technologies

- React 18 et React Router 7
- Vite 6
- CSS, Lucide et React Icons

## Installation

Prérequis : Node.js. Le code de l'application se trouve dans le dossier `LEARNBULGARE`.

```bash
git clone https://github.com/Bozeyy/LearnBulgare.git
cd LearnBulgare/LEARNBULGARE
npm install
npm run dev
```

Vite affiche ensuite l'adresse locale, par défaut [http://localhost:5173](http://localhost:5173).

## Scripts

| Commande | Rôle |
|---|---|
| `npm run dev` | Serveur de développement |
| `npm run build` | Build de production |
| `npm run preview` | Prévisualise le build |
| `npm run lint` | Vérifie le code avec ESLint |

## Structure

```text
LEARNBULGARE/src/
├── components/     En-tête et pied de page
├── context/        Choix de la langue
├── data/           Vocabulaire et questions
├── pages/course/   Cours, flashcards et quiz
└── css/            Styles
```

Pour ajouter du vocabulaire, modifiez les fichiers de `src/data/`.
