## Stati di una lezione individuale
Durante la sua vita una lezione individuale può assumere i seguenti stati:
* _Bozza_
* _Pianificata_
* _Prenotata_
* _Completata_
* _Annullata dallo staff_
* _Annullata su richiesta dell'atleta_

## Creazione di una Lezione Individuale
Una Lezione individuale può essere creata come _Bozza_ o come _Pianificata_ (fornendo anche la proprietà Evento), in entrambi i casi occorre l'attributo tipo di lezione.

#### Proprietà Richieste
* Tipo di Lezione

## Passaggi di stato
Di seguito sono elencati i possibili passaggi di stato per le Lezioni Individuali e sono descritte le condizioni necessarie per poterli effettuare.

### Pianificazione: da Bozza a Pianificata

#### Proprietà richieste
* Evento Associato
* Istruttore

#### Requisiti
* La lezione deve essere in _Bozza_.
* L'istruttore deve essere un utente attivo e non deve essere impegnato in altri Corsi, Lezioni o Attività che cadono nello stesso periodo.
* Le date di inizio e fine dell'evento associato devono essere nel futuro.

### Prenotazione: da Pianificata a Prenotata

#### Proprietà richieste
* Evento Associato
* Atleta
* Istruttore

#### Requisiti
* la lezione deve essere _Pianificata_.
* L'Atleta non deve essere impegnato in altre Lezioni o Sessioni di Corso che cadono nello stesso periodo.
* L'istruttore deve essere un utente attivo e non deve essere impegnato in altri Corsi, Lezioni o Attività che cadono nello stesso periodo.
* Le date di inizio e fine dell'evento associato devono essere nel futuro.

### Completamento: da Prenotata a Completata

#### Proprietà richieste
* Evento Associato
* Istruttore
* Atleta

#### Requisiti
* la lezione deve avere lo stato _Prenotata_.
* Le date di inizio e fine dell'evento associato devono essere nel passato.

### Annullamento: da Prenotata o Pianificata a Annullata (Staff o Atleta)

#### Proprietà richieste
* Evento Associato
* Istruttore
* Atleta

#### Requisiti
* la lezione deve avere lo stato _Pianificata_ o _Prenotata_.

## Modifica di una Lezione Individuale
In una lezione in stato di _Bozza_ è possibile modificare le seguenti proprietà:
* Istruttore
* Tipo di lezione

In una lezione in stato _Pianificata_ è possibile modificare le seguenti proprietà:
* Istruttore

In una lezione in stato _Prenotata_ è possibile modificare le seguenti proprietà:
* Istruttore

Una lezione in stato _Completata_ o _Cancellata_ (su richiesta dello Staff o dell'Atleta) non può essere modificata.

## Eliminazione di una Lezione Individuale.
Le lezioni in stato _Bozza_ o _Pianificata_ possono essere eliminate.

***
### Argomenti Correlati
* [Caratteristiche delle lezioni individuali](caratteristiche-delle-lezioni-individuali)
* [Aggiunta di una lezione individuale](aggiunta-di-una-lezione-individuale)
* [Gestione di una lezione individuale](gestione-di-una-lezione-individuale)