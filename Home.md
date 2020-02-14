# Skatepark Manager - Documentazione Tecnica
Skatepark Manager è un'applicazione web basata sul framework CakePHP 3.x per supportare la gestione di uno skatepark.

***

## Indice dei contenuti
* ### Specifiche Tecniche
    * [Requisiti di sistema.](Requisiti-di-sistema)
    * [Installazione e configurazione.](Installazione-e-configurazione)

* ### Dominio dell'Applicazione

  * [Principi Generali](principi-generali)

  * #### Utenti e ruoli
    * [Caratteristiche degli utenti.](Caratteristiche-degli-utenti)
    * [Ruoli.](ruoli)
    * [Autorizzazioni (Cakephp/ACL).](autorizzazioni)
    * [Disponibilità](Disponibilità).

  * #### Atleti
    * [Caratteristiche degli atleti.](Caratteristiche-degli-atleti)
    * [Registrazione di un atleta.](Registrazione-di-un-atleta)
    * [Gestione degli atleti.](Gestione-degli-atleti)
    * [Gestione delle iscrizioni ASI e FISR.](Gestione-delle-iscrizioni-asi-e-fisr)
    * Gestione dei responsabili (per gli atleti under 18).

  * #### Eventi
    * [Caratteristiche degli eventi.](Caratteristiche-degli-eventi)

  * #### Lezioni individuali
    * [Caratteristiche delle lezioni individuali.](Caratteristiche-delle-lezioni-individuali)
    * [Ciclo di vita di una lezione individuale.](Ciclo-di-vita-di-una-lezione-individuale)
    * [Aggiunta di una lezione individuale](aggiunta-di-una-lezione-individuale)
    * [Prenotazione di una lezione individuale](prenotazione-di-una-lezione-individuale)
    * [Completamento di una lezione individuale](completamento-di-una-lezione-individuale)
    * [Annullamento di una lezione individuale](annullamento-di-una-lezione-individuale)
    * [Eliminazione di una lezione individuale](eliminazione-di-una-lezione-individuale)
    * **Tipi di lezione individuale.**
        * [Caratteristiche di un tipo di lezione individuale.](Caratteristiche-di-un-tipo-di-lezione-individuale)
        * [Attivazione e disattivazione di un tipo di lezione individuale.](Attivazione-e-disattivazione-di-un-tipo-di-lezione-individuale)

  * #### Pacchetti di lezioni individuali
    * [Caratteristiche dei pacchetti di lezioni individuali.](Caratteristiche-dei-pacchetti-di-lezioni-individuali)
    * Ciclo di vita di un pacchetto di lezioni individuali.
    * Aggiunta di un pacchetto di lezioni individuali.
    * **Pacchetti di lezioni individuali assegnati**
        * Caratteristiche dei pacchetti di lezioni individuali assegnati.
        * Attribuzione dei pacchetti di lezioni individuali agli atleti.

  * #### Corsi
    * Caratteristiche dei corsi
    * Ciclo di vita di un corso.
    * **Iscrizioni ai corsi**
      * Caratteristiche delle iscrizioni ad un corso
      * Ciclo di vita di una iscrizione ad un corso.
    * **Sessioni dei corsi**
      * Caratteristiche delle sessioni di un corso
      * Ciclo di vita di una sessione di un corso.
      * Partecipazione alle sessioni di un corso
        * Caratteristiche dell'associazione di un atleta ad una sessione di un corso (Partecipazione).
        * Ciclo di vita di una partecipazione ad un corso.
    * **Istruttore della sessione del corso**
      * Caratteristiche dell'associazione di un istruttore ad una sessione di corso.    
    * Gestione dei corsi.
    * Gestione delle sessioni di un corso.

  * #### Attività
    * [Caratteristiche delle attività.](Caratteristiche-delle-attività)
    * [Ciclo di vita di una attività.](Ciclo-di-vita-di-una-attività)    
    * Aggiunta di una attività.
    * Eliminazione di una attività.
    * **Tipi di attività**
        * Caratteristiche dei tipi di attività.

* ### Funzioni di Amministrazione
    * [Modalità Manutenzione](Modalità-Manutenzione)
    * [Gestione Permessi/Autorizzazioni](Gestione-permessi-autorizzazioni)
    * [Archiviazione dei dati (Stagioni)](Archiviazione-dei-dati)

