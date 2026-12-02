# Roadmap IA, Science des Données & Cybersécurité — EMSI

Guide interactif en une page couvrant le parcours complet sur 3 ans de la filière **Ingénierie Informatique et Réseaux** de l'EMSI (*École Marocaine des Sciences de l'Ingénieur*), avec bascule entre deux options et deux langues (**FR / EN**).

## Options couvertes

- **Option 3 — Intelligence Artificielle & Science des Données** : **59 modules** sur 3 ans (22 en 1ʳᵉ année, 24 en 2ᵉ année, 13 en 3ᵉ année), **6 piliers** de compétences et un **Capstone final en Data Science**.
- **Option 2 — Cybersécurité & Infrastructure Réseaux** : **60 modules** sur 3 ans (22 en 1ʳᵉ année, 25 en 2ᵉ année, 13 en 3ᵉ année), **7 piliers** de compétences et un **Projet final en Cybersécurité**.

## Fonctionnalités et sections

- **Bascule de filière (`CY` / `IA`) et de langue (`EN` / `FR`)** : boutons flottants en bas à droite permettant de passer instantanément d'une option à l'autre et de traduire l'intégralité du contenu en français ou en anglais.
- **Chaîne d'apprentissage** : fil conducteur en 6 étapes reliant les fondamentaux (programmation, bases de données, statistiques/réseaux) jusqu'aux modules avancés et au projet final.
- **Explorateur de modules** :
  - Filtrage par année (`1ʳᵉ`, `2ᵉ`, `3ᵉ` année) et par pilier de compétences.
  - Recherche en direct par mot-clé.
  - Pour chaque module : objectif, compétences à valider, projet pratique conseillé et badge `★ Cœur IA / Data` ou `★ Cœur Cyber` sur les matières clés.
- **Projets jalons** : objectifs et livrables attendus pour les projets de fin de 1ʳᵉ, 2ᵉ et 3ᵉ année.
- **Certifications recommandées** : sélection progressive par année avec liens directs vers les pages officielles (Google, Microsoft, IBM, DeepLearning.AI, Databricks, Google Cloud côté IA/Data ; Google, Microsoft, CompTIA, EC-Council, OffSec, ISC2 côté Cybersécurité).
- **Comparatif des métiers & questionnaire d'orientation** : présentation détaillée de 6 métiers par option, tableau comparatif et mini-questionnaire interactif à 3 questions proposant un profil cible et un plan B.
- **Rythme de travail conseillé** : organisation hebdomadaire, mensuelle et semestrielle, ainsi que les priorités si le temps manque.
- **Thème clair / sombre automatique** : s'adapte aux préférences du système (`prefers-color-scheme`).

## Structure du projet

```text
.
├── Roadmap IA et Science des Données.html   # Application web autonome (HTML, CSS et JavaScript intégrés)
└── README.md
```

## Utilisation

Aucune installation ni étape de compilation n'est requise :

1. Ouvrir [Roadmap IA et Science des Données.html](Roadmap%20IA%20et%20Science%20des%20Donn%C3%A9es.html) directement dans un navigateur web moderne.
2. *(Optionnel)* Pour l'exécuter via un serveur HTTP local, par exemple avec Python :

```bash
python -m http.server 8000
```

> **Note** : une connexion Internet est uniquement nécessaire pour charger les polices Google Fonts (`Fraunces`, `Inter`, `JetBrains Mono`) et ouvrir les liens externes vers les certifications officielles.
