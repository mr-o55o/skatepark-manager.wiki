Le lezioni individuali sono caratterizzate dalle seguenti proprietà:
* Tipo di lezione
* Stato (prenotata, completata, annullata dallo staff, annullata dall'atleta)
* Utente (scelto tra coloro che hanno il ruolo 'Trainer')
* Atleta
* evento associato

### Regole di business per le lezioni individuali
* **Creazione di una lezione individuale**
    * Una lezione individuale ha sempre un trainer, un atleta ed un evento associato.
    * Il trainer e l'atleta non possono essere associati ad altre lezioni o attività che cadono nell'intervallo di tempo indicato dall'evento associato.
    * La data di inizio dell'evento associato non può essere inferiore a quella in cui l'evento viene creato.
    * Le proprietà di lezioni individuali completate o annullate non possono essere modificate.
* **Modifica di una lezione individuale**
    * Una volta creata una lezione individuale, l'unico attributo che è possibile modificare è il campo status.
* **Eliminazione di una lezione individuale**
    * Non è possibile eliminare le lezioni individuali.