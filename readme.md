# 📋 Système de Gestion de Tâches avec GraphQL

> API de gestion de tâches construite avec **Node.js**, **Express** et **Apollo Server** — TP5 Matière SoA & Microservices

---


## 📖 À propos

Ce projet est une API GraphQL permettant de gérer des tâches (*tasks*). Il a été réalisé dans le cadre du **TP5 : Système de gestion de tâches avec GraphQL** (Matière : SoA et Microservices — 4Info, A.U. 2025/2026).

L'API expose un schéma GraphQL complet permettant de :
- Consulter toutes les tâches ou une tâche spécifique
- Créer, modifier et supprimer des tâches
- Marquer une tâche comme terminée
- Modifier la description d'une tâche

---

## 🗂 Architecture du projet

```
tp-graphql/
├── screenshots/
│   └── image.png           # Captures d'écran Apollo Sandbox
├── index.js                # Point d'entrée — serveur Express + Apollo
├── taskSchema.gql          # Schéma GraphQL (types, queries, mutations)
├── taskSchema.js           # Chargement et compilation du schéma
├── taskResolver.js         # Résolveurs (logique métier)
├── package.json
├── package-lock.json
└── README.md
```

---

## 🛠 Technologies utilisées

| Technologie | Rôle |
|---|---|
| [Node.js](https://nodejs.org/) | Runtime JavaScript côté serveur |
| [Express](https://expressjs.com/) | Framework web HTTP |
| [Apollo Server v4](https://www.apollographql.com/docs/apollo-server/) | Serveur GraphQL |
| [GraphQL](https://graphql.org/) | Langage de requête pour API |
| [@graphql-tools/schema](https://the-guild.dev/graphql/tools) | Construction du schéma avec résolveurs |

---

## ✅ Prérequis

- **Node.js** v18+ — [Télécharger](https://nodejs.org/en/download)
- **npm** v9+

```bash
# Vérifier les versions installées
node -v
npm -v
```

---

## 📦 Installation

```bash
# 1. Cloner le dépôt
git clone https://github.com/<votre-username>/tp-graphql.git
cd tp-graphql

# 2. Installer les dépendances
npm install
```

---

## 🚀 Démarrage

```bash
node index.js
```

Le serveur démarre sur **http://localhost:5000**.

Ouvrir l'interface **Apollo Sandbox** dans le navigateur :

```
http://localhost:5000/graphql
```

---

## 📐 Schéma GraphQL

### Types

```graphql
type Task {
  id: ID!
  title: String!
  description: String!
  completed: Boolean!
  duration: Int          # Durée estimée en minutes (Étape 11)
}
```

### Queries

| Query | Description |
|---|---|
| `tasks` | Retourne toutes les tâches |
| `task(id: ID!)` | Retourne une tâche par son ID |

### Mutations

| Mutation | Description |
|---|---|
| `addTask(...)` | Crée une nouvelle tâche |
| `completeTask(id: ID!)` | Marque une tâche comme terminée |
| `changeDescription(id, description)` | Modifie la description d'une tâche |
| `deleteTask(id: ID!)` | Supprime une tâche par son ID |

---

## 💡 Exemples de Requêtes

### 🔍 Récupérer toutes les tâches

![GETALLTasks](screenshots/GetAllTasks.png)



### ➕ Ajouter une nouvelle tâche

![AddTask](screenshots/AddTask.png)

### ✅ Marquer une tâche comme terminée
![CompleteTask](screenshots/CompleteTask.png)


### Ajouter au schéma de données une variable duration de type entier

![Ajouter duration](screenshots/AjoutSchemaDuration.png)


### Ajouter mutation changeDescription et deleteTask

![Ajoutmutation](screenshots/Ajoutmutation.png)

### ✏️ Modifier la description d'une tâche

![ChangeDesc](screenshots/ChangeDesc.png)

### 🗑️ Supprimer une tâche

![deleteTask](screenshots/deleteTask.png)

### 🔍 Récupérer toutes les tâches apres la modification de taskSchema.gql et taskResolver.js

![GetTasksUpdate](screenshots/GetTasksUpdate.png)

## 👨‍💻 Auteur
Souha Guezguez

