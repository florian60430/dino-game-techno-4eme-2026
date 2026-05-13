# Dino Game — Projet Techno 4ème

Un mini-jeu "Dino Chrome" en HTML/CSS/JavaScript vanilla, conçu comme base pédagogique pour un projet en groupes.

La classe est divisée en **5 groupes**. Chaque groupe a la responsabilité d'**un module** du jeu. Le fichier `index.html` contient une **version stub** (= squelette fonctionnel mais simplifié) de chaque module : le jeu tourne dès le premier lancement, et chaque stub est remplacé en classe par le code basé sur l'**algorigramme** du groupe.

---

## 🚀 Lancer le jeu en local

Aucune installation, aucune dépendance.

1. Ouvrir le dossier du projet.
2. Double-cliquer sur `index.html`.
3. Appuyer sur **ESPACE** pour démarrer, sauter, ou rejouer.

> Astuce : pour rafraîchir après une modification du code, recharger la page avec **Ctrl + R** (Windows) ou **Cmd + R** (Mac).

---

## 🧩 Structure du projet

```
.
├── index.html   ← le jeu complet (HTML + CSS + JS)
└── README.md    ← ce fichier
```

Tout le jeu tient dans **un seul fichier**. Le JavaScript est découpé en sections clairement délimitées par des bannières de commentaires.

---

## 👥 Les 5 modules

Chaque module est repérable dans `index.html` par une bannière du type :

```js
// ============================================
// MODULE X — [Nom] (Groupe X)
// TODO: Remplacer le stub par le code basé sur l'algorigramme
// ============================================
```

| # | Module                    | Groupe | Rôle                                                            |
|---|---------------------------|--------|-----------------------------------------------------------------|
| 1 | **Personnage**            | 1      | Le dino : position, saut, gravité, affichage                    |
| 2 | **Obstacles**             | 2      | Les cactus : apparition, déplacement, accélération              |
| 3 | **Collision**             | 3      | Détection de collision entre le dino et un obstacle             |
| 4 | **Score**                 | 4      | Compteur de score + record de la session                        |
| 5 | **Écrans & redémarrage**  | 5      | Écran d'accueil, écran "game over", crédits, redémarrage         |

---

## 🔧 Remplacer un stub par le code d'un groupe

1. Ouvrir `index.html` dans un éditeur.
2. Repérer la bannière `// MODULE X — ...`.
3. Remplacer le **corps des fonctions** (méthodes `update`, `draw`, `jump`, fonction `verifierCollision`, etc.) par le code traduit depuis l'algorigramme du groupe.
4. **Ne pas changer les noms** des fonctions, des méthodes, ni les noms des variables globales déjà partagées (`personnage`, `obstacles`, `score`, `record`, `etat`, etc.) : les autres modules en dépendent.
5. Sauvegarder et recharger la page.

> Si un groupe casse son module, les autres modules continuent de fonctionner — chaque module est conçu pour être remplaçable indépendamment.

---

## 🎨 Modifier les hooks de design

Tout en haut du `<script>` se trouve une section **CONFIG DESIGN** avec 5 constantes :

```js
const PERSONNAGE_TYPE   = '🦖';        // Groupe 1
const OBSTACLE_TYPE     = '🌵';        // Groupe 2
const GAME_OVER_MESSAGE = 'GAME OVER'; // Groupe 3
const SCORE_LABEL       = 'Score : ';  // Groupe 4
const THEME_FOND        = '#f5e6c8';   // Groupe 5
```

C'est là qu'on branche en direct les choix esthétiques de chaque groupe :
- Changer l'**emoji** du personnage ou de l'obstacle (`🦖` → `🐱`, `🌵` → `🪨`...).
- Changer le **message de game over** (`'GAME OVER'` → `'PERDU !'`).
- Changer le **libellé du score** ou la **couleur de fond** (`'#f5e6c8'` → `'#cce7ff'` pour un thème ciel, etc.).

Juste en dessous, l'objet `CREDITS` permet de saisir les **noms des élèves** par groupe pour les afficher sur l'écran d'accueil.

---

## 🎮 Contrôles

| Touche       | Action                                   |
|--------------|------------------------------------------|
| **Espace**   | Démarrer / Sauter / Rejouer après un Game Over |

---

## ⚙️ Caractéristiques techniques

- HTML + CSS + JavaScript vanilla, **aucune dépendance**.
- Canvas 2D 800×300.
- Boucle de jeu 60 FPS via `requestAnimationFrame`.
- Code commenté en français, objets simples (pas de classes ES6).
- Variables et fonctions nommées en français quand c'est naturel (`personnage`, `obstacles`, `verifierCollision`, `dessinerAccueil`, etc.).

---

## 📜 Licence

Projet pédagogique — libre d'utilisation et de modification.
