# Plan de test 

Ce document décrit les scénarios de test que notre équipe a utilisés pour valider les principales fonctionnalités de l'application **App_Facture**.

---

## Objectifs du test

- Vérifier que l’application fonctionne correctement selon les exigences.
- Identifier les erreurs ou comportements inattendus.
- Confirmer que chaque fonctionnalité est utilisable par l'utilisateur final.

---

## Environnement de test

| Élément         | Détail                        |
|----------------|-------------------------------|
| OS              | Windows 10 / 11               |
| IDE             | Visual Studio 2022            |
| Framework       | .NET 8.0                      |
| Base de données | SQLite (locale)               |
| Mode de test    | Test manuel (interactions UI) |

---

## Scénarios testés

| Fonctionnalité               | Étapes du test                                         | Résultat attendu               | Statut |
|-----------------------------|--------------------------------------------------------|--------------------------------|--------|
| Création d’une facture      | Ajouter client → ajouter services → cliquer « Créer » | Une facture est générée       | ✅ OK |
| Génération PDF              | Cliquer sur « Générer PDF » dans une facture          | Un fichier PDF est créé        | ✅ OK |
| Envoi de courriel           | Entrer une adresse valide → cliquer « Envoyer »       | L’e-mail est reçu              | ✅ OK |
| Ajout d’un nouveau client   | Cliquer « Ajouter client » → remplir formulaire       | Le client s’ajoute à la liste  | ✅ OK |
| Suppression de facture      | Sélectionner facture → cliquer « Supprimer »          | Facture retirée de l’historique| ✅ OK |
| Modification client         | Sélectionner client → modifier champs → sauvegarder   | Données mises à jour           | ✅ OK |

---

## Tests de régression

- Chaque nouvelle fonctionnalité a été testée pour vérifier qu’elle ne **brise pas** les autres fonctionnalités.
---

## 📌 Remarques

- Les tests ont été effectués manuellement par les membres de l’équipe.
- Pour le moment, aucun test unitaire automatisé n’a été mis en place.

---
