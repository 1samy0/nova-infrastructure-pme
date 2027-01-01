# NOVA

**Le projet en une phrase :** créer toute l'informatique d'une petite entreprise qui n'avait rien, avec des logiciels libres.

Projet d'école (ESIEA, 2025, 6 mois), réalisé à 5. **Mon rôle : administrateur systèmes et réseaux dans l'équipe.**

L'entreprise est fictive : Créations Lumineuses Durand.

## Ce qu'on a proposé

| Le besoin | L'outil choisi | À quoi il sert |
| --- | --- | --- |
| Faire tourner plusieurs serveurs sur une machine | **Proxmox** | Il crée des machines virtuelles |
| Un seul compte par employé | **Active Directory** | L'annuaire de l'entreprise : comptes, groupes, droits |
| Partager des fichiers | **Nextcloud** | Comme Google Drive, mais chez nous |
| Faire des visios | **BigBlueButton** | Comme Teams, mais chez nous |
| Se protéger d'Internet | **pfSense** | Le pare-feu, avec un VPN pour le télétravail |
| Suivre les pannes | **Ticketing** (Zammad / OTRS) | Chaque problème devient un ticket |
| Ne rien perdre | **Sauvegardes** | Des copies automatiques des données |

```mermaid
flowchart LR
    I((Internet)) --> P[pfSense] --> X[Proxmox]
    X --> A[Active Directory]
    X --> N[Nextcloud]
    X --> B[BigBlueButton]
    X --> T[Ticketing]
    X --> S[Sauvegardes]
```

## Comment on a travaillé

- En **méthode agile** : une liste de besoins, découpée en 4 livraisons ([voir la liste](docs/product-backlog.md)).
- Les tâches sur Notion, les documents sur Teams ([voir l'organisation](docs/gestion-documentaire.md)).

## Pourquoi il n'y a pas de code ici

Les serveurs ont été configurés directement sur les machines virtuelles du projet. Ce dépôt présente le projet et ses documents.

La pipeline est donc toute petite : à chaque modification, GitHub vérifie que les documents sont bien écrits (**lint**).

## L'équipe

Jonadab (chef de projet), Samy, Yasmine, Trisha et Yann.
