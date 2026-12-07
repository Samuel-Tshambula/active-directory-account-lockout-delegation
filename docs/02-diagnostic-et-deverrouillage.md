# Diagnostic et déverrouillage d’un compte

Cette procédure décrit comment configurer la stratégie de verrouillage, reproduire un verrouillage dans le laboratoire, rechercher son origine, puis déverrouiller le compte et réinitialiser son mot de passe.

## 1. Configurer la stratégie de verrouillage

Dans la console **Gestion de stratégie de groupe** (`gpmc.msc`), ouvrir la GPO utilisée pour la stratégie de verrouillage du domaine `wazi.lan`.

Configurer les paramètres suivants :

| Paramètre | Valeur |
|---|---:|
| Seuil de verrouillage du compte | 5 tentatives |
| Durée du verrouillage du compte | 15 minutes |
| Réinitialiser le compteur de verrouillage après | 15 minutes |

Les paramètres se trouvent dans :

**Configuration ordinateur → Stratégies → Paramètres Windows → Paramètres de sécurité → Stratégies de compte → Stratégie de verrouillage du compte**

Appliquer la GPO puis vérifier qu’elle est correctement reçue sur `CLIENT1-AD01`.

![GPO de verrouillage](../screenshots/02-gpo-verrouillage.png)

## 2. Reproduire le verrouillage

Sur `CLIENT1-AD01`, utiliser le compte de test `MKabeya`, situé dans l’OU `WAZI BANK/RH`, et saisir cinq fois un mot de passe incorrect.

Windows doit afficher un message indiquant que le compte est verrouillé.

![Message de verrouillage](../screenshots/03-message-verrouillage.png)

## 3. Diagnostiquer l’origine du verrouillage

Sur le contrôleur de domaine `SRV-AD01` :

1. Ouvrir l’Observateur d’événements avec `eventvwr.msc`.
2. Accéder à **Journaux Windows → Sécurité**.
3. Cliquer sur **Filtrer le journal actuel**.
4. Saisir l’identifiant d’événement `4740`.
5. Ouvrir l’événement correspondant au compte `MKabeya`.

L’événement 4740 permet d’identifier :

- le compte utilisateur verrouillé ;
- l’ordinateur à l’origine du verrouillage ;
- l’heure du verrouillage ;
- le contrôleur ayant enregistré l’événement.

Dans le laboratoire, l’ordinateur à l’origine du verrouillage est `CLIENT1-AD01`.

![Accueil de l’Observateur d’événements](../screenshots/04a-accueil-eventvwr.png)

![Filtre du journal Sécurité](../screenshots/04b-filtre-journal.png)

![Événement 4740](../screenshots/04c-evenement-4740.png)

## 4. Déverrouiller le compte

Ouvrir la console **Utilisateurs et ordinateurs Active Directory** avec `dsa.msc` :

1. Parcourir l’OU `WAZI BANK/RH`.
2. Faire un clic droit sur `MKabeya`.
3. Choisir **Propriétés**.
4. Ouvrir l’onglet **Compte**.
5. Cocher **Déverrouiller le compte** si l’option est disponible.
6. Cliquer sur **Appliquer**, puis sur **OK**.

![Déblocage graphique du compte](../screenshots/05-deblocage-graphique.png)

## 5. Réinitialiser le mot de passe

Dans ADUC :

1. Faire un clic droit sur `MKabeya`.
2. Choisir **Réinitialiser le mot de passe**.
3. Saisir un mot de passe temporaire conforme à la politique du domaine.
4. Cocher **L’utilisateur doit changer le mot de passe à la prochaine ouverture de session**.
5. Confirmer.

Le mot de passe temporaire ne doit jamais être publié dans le dépôt, dans les captures d’écran ou dans les scripts.

![Réinitialisation du mot de passe](../screenshots/06-reinitialiser-mdp.png)

## 6. Vérifications PowerShell

Depuis une session autorisée disposant des outils Active Directory :

```powershell
# Rechercher les comptes actuellement verrouillés
Search-ADAccount -LockedOut

# Vérifier l'état du compte MKabeya
Get-ADUser -Identity MKabeya -Properties LockedOut |
    Select-Object Name, SamAccountName, LockedOut

# Débloquer le compte depuis une session disposant des droits appropriés
Unlock-ADAccount -Identity MKabeya
 ```
- [Cliquer pour passer à l'étape suivante](./03-delegation-helpdesk.md)
