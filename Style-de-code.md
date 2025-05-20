# Style de code 

Voici les conventions que notre équipe suit pour assurer la clarté et la cohérence du code dans le projet **App_Facture**.

---

## Nommage

| Élément         | Style utilisé     | Exemple                         |
|----------------|-------------------|----------------------------------|
| Classes        | `PascalCase`      | `FactureService`, `ClientViewModel` |
| Méthodes       | `PascalCase`      | `EnvoyerMail()`, `GenererPDF()`     |
| Variables      | `camelCase`       | `totalFacture`, `clientCourant`     |
| Propriétés     | `PascalCase`      | `NomClient`, `MontantTotal`         |
| Commandes MVVM | `RelayCommand`    | `AjouterFactureCommand`             |

---

## Organisation des fichiers

| Dossier           | Contenu principal                                   |
|-------------------|-----------------------------------------------------|
| `Model/`          | Classes de données                                  |
| `ViewModel/`      | Fichiers MVVM                                       |
| `Views/`          | XAML + Code-behind                                  |
| `image/`          | les images du fronend                               |
| `Data/`           | `AppDbContext.cs`, configuration EF Core            |


---

## Règles spécifiques

- **Jamais** de logique métier dans les fichiers `.xaml.cs` → elle va dans le ViewModel
- Utiliser `RelayCommand` pour connecter les boutons aux actions
- Préférer `ObservableCollection<T>` pour les listes dans l'interface
---

## Bonnes pratiques MVVM

- Toujours faire le **binding** dans le XAML (pas dans le code-behind)
- Grouper les `Command` ensemble dans le `ViewModel`
- Injecter par le constructeur si besoin

---
