# Délégation au support Helpdesk

Cette procédure explique comment permettre au technicien `PIlunga` de réinitialiser les mots de passe et de déverrouiller les comptes de l’OU `WAZI BANK/RH`, sans lui donner de droits d’administrateur du domaine.

## 1. Déléguer la réinitialisation des mots de passe

Dans ADUC (`dsa.msc`) :

1. Faire un clic droit sur l’OU `WAZI BANK/RH`.
2. Cliquer sur **Délégation de contrôle**.
3. Cliquer sur **Suivant**.
4. Ajouter `PIlunga`, puis cliquer sur **OK**.
5. Sélectionner **Réinitialiser les mots de passe utilisateur et forcer le changement de mot de passe à la prochaine ouverture de session**.
6. Cliquer sur **Suivant**, puis sur **Terminer**.

![Délégation de la réinitialisation](../screenshots/07c-delegation-reinitialiser-coche.png)

Cette délégation limite les opérations à l’OU `RH`. Aucun droit d’administrateur du domaine n’est accordé.

## 2. Déléguer le déverrouillage des comptes

Dans ADUC :

1. Faire un clic droit sur l’OU `WAZI BANK/RH`.
2. Cliquer sur **Délégation de contrôle**.
3. Sélectionner `PIlunga`.
4. Choisir **Créer une tâche personnalisée à déléguer**.
5. Sélectionner **Uniquement les objets suivants dans le dossier**.
6. Cocher **Objets Utilisateur**.
7. Sélectionner **Autorisations spécifiques**.
8. Autoriser les propriétés suivantes :
   - **Lire lockoutTime** ;
   - **Écrire lockoutTime**.

Les autorisations **Lire et écrire lockoutTime** permettent au support de consulter et modifier l’état de verrouillage des comptes concernés.

## 3. Vérifier la délégation

Se connecter sur `CLIENT1-AD01` avec le compte `PIlunga`, puis ouvrir ADUC avec les droits disponibles sur le domaine.

Depuis cette session :

1. Localiser le compte `MKabeya` dans l’OU `WAZI BANK/RH`.
2. Réinitialiser son mot de passe.
3. Déverrouiller son compte.
4. Vérifier qu’un compte situé dans une autre OU, comme `JMbuyi`, ne peut pas être modifié.

Ces tests permettent de confirmer que les droits sont limités à l’OU `RH`.

## 4. Opérations PowerShell

Depuis une session disposant des droits délégués :

```powershell
# Vérifier l'état du compte MKabeya
Get-ADUser -Identity MKabeya -Properties LockedOut |
    Select-Object Name, SamAccountName, LockedOut
```

```powershell
# Déverrouiller le compte MKabeya
Unlock-ADAccount -Identity MKabeya
```

## 5. Test de limitation des droits

Il est important de vérifier deux situations :

- `PIlunga` peut réinitialiser et déverrouiller `MKabeya`, qui se trouve dans l’OU `RH`.
- `PIlunga` ne peut pas modifier `JMbuyi` ou un autre compte situé hors de l’OU `RH`.

Ce test démontre que la délégation respecte le principe du moindre privilège.
