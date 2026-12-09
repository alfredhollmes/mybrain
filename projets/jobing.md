# Projet jobing

> Recherche d'emploi de Franck : candidatures, suivi des réponses.

- **Agent responsable** : claude
- **Tag projet** : `project/jobing`
- **Procédure détaillée** : skill `jobing-candidature` (source de vérité : JOBING-WIKI, sur le Mac de Franck)

## Mails concernés

Les mails des sites carrière et des ATS arrivent dans le Gmail personnel de Franck, puis sont transférés à Alfred par des filtres (un par site) :
- confirmations de candidature, réponses, refus, demandes d'entretien → `actor/claimed-by-claude`, `project/jobing` ;
- alertes d'offres (LinkedIn, Indeed, Apec) → à préciser par Franck : jobing ou veille ?

## Statuts

- Accusé de réception, refus : `status/close` une fois consigné dans la fiche de l'opportunité.
- Réponse positive, demande d'entretien : signalée tout de suite à Franck, reste en `status/wip` jusqu'à ce qu'il l'ait traitée.
