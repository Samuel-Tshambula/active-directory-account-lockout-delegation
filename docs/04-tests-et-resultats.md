# Tests et résultats

## Tests de validation

- Le compte `MKabeya` se verrouille après 5 tentatives de connexion incorrectes.
- L’événement **4740** apparaît dans l’Observateur d’événements de `SRV-AD01`.
- L’événement identifie `CLIENT1-AD01` comme ordinateur à l’origine du verrouillage.
- Le compte `MKabeya` peut être débloqué depuis ADUC.
- Le mot de passe de `MKabeya` peut être réinitialisé avec changement obligatoire à la prochaine ouverture de session.
- Le compte `PIlunga` peut déverrouiller `MKabeya` grâce aux droits délégués sur l’OU RH.
- `PIlunga` ne doit pas pouvoir modifier un compte situé hors de l’OU RH, comme `JMbuyi`.

## Résultats obtenus

La délégation fonctionne pour les opérations nécessaires au support sans attribuer de droits d’administrateur du domaine.

Le test hors de l’OU RH doit être effectué pour confirmer que les autorisations restent limitées.

## Ce que j’ai appris

- La stratégie de verrouillage contrôle le nombre de tentatives et le délai avant déverrouillage.
- L’événement 4740 permet d’identifier le compte verrouillé et l’ordinateur à l’origine des tentatives.
- La réinitialisation d’un mot de passe et le déverrouillage d’un compte sont deux opérations différentes.
- Une délégation Active Directory peut être limitée à une OU et à des propriétés précises.
- Le principe du moindre privilège réduit les risques liés aux opérations du support.

## Prochain laboratoire

Pour le prochain projet, la délégation sera accordée à un groupe de sécurité `GRP-Helpdesk` plutôt qu’au compte individuel `PIlunga`.

Le laboratoire pourra également couvrir l’administration depuis `CLIENT1-AD01` avec les outils RSAT.
