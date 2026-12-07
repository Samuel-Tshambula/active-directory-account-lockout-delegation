# Gestion des verrouillages de comptes dans Active Directory

Projet pratique réalisé dans un laboratoire Windows Server avec Active Directory Domain Services.

Ce projet couvre le diagnostic des verrouillages de comptes, leur déverrouillage, la réinitialisation des mots de passe et la délégation de ces tâches au support IT selon le principe du moindre privilège.

> Toutes les machines, comptes et données présents dans ce projet sont fictifs.

## Objectifs

- Comprendre le fonctionnement d'une stratégie de verrouillage de comptes.
- Identifier un verrouillage grâce à l'événement Active Directory 4740.
- Déverrouiller un compte et réinitialiser son mot de passe.
- Déléguer uniquement les opérations nécessaires à un technicien du support.
- Vérifier que les droits restent limités à une OU.

## Environnement de lab

| Élément | Valeur |
|---|---|
| Domaine | `lab.local` |
| Contrôleur de domaine | Windows Server |
| Poste client | Windows joint au domaine |
| Structure | OU Utilisateurs, OU Support |
| Compte utilisateur | Compte de test |
| Compte support | Compte Helpdesk de test |

## Compétences démontrées

- Active Directory Domain Services
- Group Policy
- Diagnostic des verrouillages de comptes
- Observateur d'événements
- Réinitialisation et déverrouillage de comptes
- Délégation Active Directory
- Documentation technique
- PowerShell

## Résultats

- Le compte de test se verrouille après le nombre de tentatives défini dans la GPO.
- L'événement 4740 permet d'identifier le compte concerné et le poste à l'origine du verrouillage.
- Le compte est déverrouillé et son mot de passe est réinitialisé.
- Le compte du support peut effectuer les opérations délégues uniquement sur l'OU autorisée.
- Les comptes situés hors de cette OU ne peuvent pas être modifiés par le support.

## Documentation détaillée

- [Présentation du projet](docs/01-presentation.md)
- [Environnement du lab](docs/02-environnement.md)
- [Diagnostic et déverrouillage](docs/03-diagnostic-et-deverrouillage.md)
- [Délégation au Helpdesk](docs/04-delegation-helpdesk.md)
- [Tests et résultats](docs/05-tests-et-resultats.md)

## Captures d'écran

Les captures anonymisées de la procédure sont disponibles dans le dossier [screenshots](screenshots/).

## Limites

Ce dépôt présente un environnement de laboratoire. Les captures et noms utilisés sont fictifs et ne représentent pas une infrastructure de production.
