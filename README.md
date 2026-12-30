# NOVA – Infrastructure IT pour une PME

Projet d'équipe ESIEA (semestre 3, Bachelor cybersécurité & infrastructures), réalisé en 2025 sur 6 mois.

Le client fictif, **Créations Lumineuses Durand**, est une petite entreprise sans vraie informatique. Le but du projet :
lui proposer une infrastructure interne complète, sécurisée et sauvegardée, entièrement en logiciels libres
et hébergée sur ses propres serveurs.

> Ce dépôt présente le projet et son organisation. Il ne contient pas de code : la configuration a été faite
> sur les machines virtuelles du projet et n'a pas été versionnée ici.

## L'équipe

Équipe de 5 étudiants : Jonadab (chef de projet), Samy, Yasmine, Trisha et Yann.
J'étais **membre de l'équipe** (je n'étais pas le chef de projet).

## Les services prévus

| Besoin de l'entreprise | Solution retenue |
|---|---|
| Centraliser les services | Virtualisation avec **Proxmox** |
| Un seul compte pour tout | **Active Directory** (comptes, groupes, GPO) |
| Partager des fichiers | **Nextcloud** |
| Faire des visioconférences | **BigBlueButton** |
| Sécuriser le réseau et le télétravail | Pare-feu **pfSense** + VPN |
| Déclarer et suivre les problèmes | Outil de ticketing (**Zammad / OTRS**) |
| Ne pas perdre de données | Sauvegardes automatisées et tests de restauration |

```mermaid
flowchart LR
    Internet((Internet)) --> PF[pfSense<br/>pare-feu + VPN]
    PF --> PX[Hyperviseur Proxmox]
    PX --> AD[Active Directory]
    PX --> NC[Nextcloud]
    PX --> BBB[BigBlueButton]
    PX --> TK[Ticketing]
    PX --> BK[Sauvegardes]
    AD -. comptes .-> NC
    AD -. comptes .-> TK
```

## Organisation du projet

- Méthode agile : product backlog avec thèmes, epics et user stories, puis 4 releases
  (voir [docs/product-backlog.md](docs/product-backlog.md)).
- Suivi des tâches en kanban sur **Notion**, documents finaux sur **Microsoft Teams**, fichiers techniques sur
  **Git** (voir [docs/gestion-documentaire.md](docs/gestion-documentaire.md)).
- Livrables : dossier technique, documentation administrateur et utilisateur, affiche et soutenance.

## Ce que ce projet m'a appris

- Partir d'un besoin métier (user stories) pour choisir des outils techniques.
- Comment les services d'une entreprise dépendent les uns des autres (annuaire, réseau, sauvegardes).
- Travailler en équipe avec un backlog, des releases et un point chaque semaine.
