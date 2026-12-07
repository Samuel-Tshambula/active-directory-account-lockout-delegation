## Délégation de contrôle au support sur l’OU RH

**Objectif :** permettre au technicien `PIlunga` de réinitialiser les mots de passe et de débloquer les comptes de l’OU RH, sans lui donner de droits d’administrateur du domaine.

### 1. Ouvrir la délégation de contrôle

Dans `dsa.msc`, fais un clic droit sur l’OU **RH**, puis sélectionne **Délégation de contrôle**.

![Clic droit sur l’OU](../screenshots/07a-delegation-clic-droit.png)

### 2. Ajouter le technicien du support

Dans l’assistant de délégation :

1. Clique sur **Suivant**.
2. Clique sur **Ajouter**.
3. Sélectionne le technicien `PIlunga`.
4. Clique sur **OK**, puis sur **Suivant**.

![Ajout du technicien](../screenshots/07b-delegation-ajout-support.png)

### 3. Déléguer la réinitialisation des mots de passe

Sélectionne la tâche commune :

**Réinitialiser les mots de passe utilisateur et forcer le changement de mot de passe à la prochaine ouverture de session**

Clique ensuite sur **Suivant**, puis sur **Terminer**.

![Réinitialiser coché](../screenshots/07c-delegation-reinitialiser-coche.png)

### 4. Déléguer le déblocage des comptes

Pour déléguer le déverrouillage, lance une nouvelle fois **Délégation de contrôle** sur l’OU RH.

Sélectionne :

- **Créer une tâche personnalisée à déléguer** ;
- puis **Suivant**.

![Tâche personnalisée](../screenshots/07d-delegation-tache-personnalisee.png)

### 5. Limiter la délégation aux objets utilisateur

Choisis :

- **Seulement les objets suivants du dossier** ;
- **Objets Utilisateur**.

![Objets utilisateur](../screenshots/07e-delegation-objets-utilisateur.png)

### 6. Autoriser les propriétés de verrouillage

Dans les autorisations, choisis :

- **Spécifiques aux propriétés** ;
- **Lire lockoutTime** ;
- **Écrire lockoutTime**.

Termine l’assistant en cliquant sur **Suivant**, puis **Terminer**.

![lockoutTime lecture et écriture](../screenshots/07f-delegation-lockouttime.png)

## Test avec le compte du support

Connecte-toi avec le compte `PIlunga`, puis vérifie que tu peux déverrouiller le compte `MKabeya` dans l’OU RH.

Le test confirme que `PIlunga` peut effectuer l’opération grâce à la délégation, sans disposer de droits d’administrateur du domaine.

![Test de déblocage avec le compte du support](../screenshots/08-test-deblocage-helpdesk.png)

[Cliquer pour passer à l'étape suivante](./04-tests-et-resultats.md)
