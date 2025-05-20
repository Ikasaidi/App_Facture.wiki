# Gestion des branches Git 

Voici l'organisation actuelle de notre dépôt Git pour le projet **App_Facture**, avec les branches utilisées par chacun des membres de l’équipe.

---

## 🗂️ Branches utilisées

| Branche         | Utilisation                      |
|-----------------|-----------------------------------|
| `main`          | Branche principale stable         |
| `dev.ikram`     | Branche personnelle – Ikram       |
| `dev.yislaine`  | Branche personnelle – Yislaine    |
| `devKevin`      | Branche personnelle – Kevin       |
| `dev.Kevin`     | Branche personnelle – Kevin       |
| `devChadi`      | Branche personnelle – Chadi       |
| `dev`           | Branche de développement générale |

---

## Workflow Git de l’équipe

### 1. Travailler dans sa propre branche

Chaque membre code dans sa branche (`dev.ikram`, `dev.yislaine`, etc.) sans toucher à `main`.

---

### 2. Créer une Pull Request

Quand une tâche est terminée :

- Crée une **pull request vers `dev`**
- La PR doit respecter la [Definition of Done](Definition-of-Done)
- Elle doit être validée par au moins un autre membre

---

### 3. Merge dans `dev`

Une fois la PR approuvée :

```bash
git checkout dev
git pull
git merge dev.nom
```

---

## Bonnes pratiques

- Une branche par personne
- Une PR claire par fonctionnalité
- Des messages de commit explicites. 
- Ne jamais travailler directement dans `main`

---

> La version finale se retrouve sur la branche `main`.