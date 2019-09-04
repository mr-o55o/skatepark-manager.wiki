L'accesso alle diverse funzionalità è basato sul ruolo dell'utente che utilizza l'applicazione ed è gestito attraverso il plugin [Cakephp/acl](https://github.com/cakephp/acl).

### Principi di funzionamento del plugin
Senza voler approfondire troppo la questione, si considerano i seguenti elementi:
* ACO - Access Control Object - sono gli elementi a cui si intende accedere (le varie funzioni dell'applicazione) organizzati in una gerarchia
* ARO - Access Request Object - sono gli elementi che intendono accedere (Gli utenti dell'applicazione) organizzati in una gerarchia.

Il plugin dispone di una console/shell per gestire ACO e ARO e la loro relazione.

Creando coppie di ARO e ACO, si stabilisce chi può accedere a cosa.
Ci si riferisce ad ARO e ACO attraverso i loro alias che sfruttano la dot notation, quindi, ad esempio:
* la ARO con alias Roles.1 rappresenta l'entità con id 1 nel modello Roles.
* la ACO con alias controllers.Users.index rappresenta la action index del controller Users

### Principali comandi
Aggiornamento delle risorse:
`bin/cake acl_extras aco_sync`

Visualizzazione degli ACO:
`bin/cake acl view aco`

Visualizzazione degli ARO:
`bin/cake acl view aro`

Attribuzione dell'autorizzazione su un ACO per un ARO
`bin/cake acl grant [ARO_ALIAS] [ACO_ALIAS]`

Negazione dell'autorizzazione su un ACO per un ARO
`bin/cake acl deny [ARO_ALIAS] [ACO_ALIAS]`

### Matrice delle autorizzazioni
Nel seguente foglio elettronico è rappresentata la matrice delle autorizzazioni attualmente implementata in Cakephp/acl:

### [Skatepark Manager Authorization Matrix v1.0](https://docs.google.com/spreadsheets/d/1LL4UPYn4PRhOFRtj2wR79fH_uDx-QOtv7rIf31vFMoE/edit?usp=sharing)


***
### Argomenti Correlati
* [Caratteristiche degli utenti](caratteristiche-degli-utenti)
* [Ruoli](ruoli)