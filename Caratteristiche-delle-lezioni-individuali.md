Le lezioni individuali sono caratterizzate dalle seguenti proprietà:
* Tipo di lezione
* Stato (prenotata, completata, annullata dallo staff, annullata dall'atleta)
* Istruttore (utente scelto tra coloro che hanno il ruolo 'Trainer')
* Atleta
* evento associato

[Lezioni individuali - Modello logico - File PNG](https://drive.google.com/file/d/1jYTZZSAodj5pjB3rR_pllO3nySUpvpAT/view)

### Regole di business per le lezioni individuali
* Una lezione individuale nasce in stato _prenotata_, ha sempre un trainer, un atleta ed un evento associato.
* Nel momento in cui una attività viene creata, l'istruttore e l'atleta a questa associati non possono essere impegnati in altre lezioni, corsi o attività che cadono nello stesso lasso di tempo, inoltre l'istruttore deve aver dato la propria disponibilità per il giorno.
* La data di inizio dell'evento associato non può essere inferiore a quella in cui l'evento viene creato.
* Una volta creata una lezione individuale, l'unico attributo che è possibile modificare è il campo status.
* Non è possibile eliminare le lezioni individuali create.
* L'utente associato alla lezione deve avere il ruolo _Trainer_.


***
### Argomenti Correlati
[Ciclo di vita di una lezione individuale](ciclo-di-vita-di-una-lezione-individuale)
