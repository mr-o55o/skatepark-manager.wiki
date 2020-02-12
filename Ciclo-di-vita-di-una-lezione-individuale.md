## Stati di una lezione individuale
Durante la sua vita una lezione individuale può assumere i seguenti stati:
* Bozza
* Pianificata
* Prenotata
* Completata
* Annullata dallo staff
* Annullata su richiesta dell'atleta

## Creazione di una Lezione Individuale
Una Lezione individuale può essere creata come Bozza o come Pianificata (fornendo anche la proprietà Evento), in entrambi i casi occorre l'attributo tipo di lezione.

## Passaggi di stato
Di seguito sono elencati i possibili passaggi di stato per le Lezioni Individuali e sono descritte le condizioni necessarie per poterli effettuare.

### Pianificazione: da Bozza a Pianificata

#### Proprietà richieste
* Tipo lezione
* Evento Associato
* Istruttore

#### Requisiti
* La lezione deve essere in bozza.
* L'istruttore non deve essere impegnato in altri Corsi, Lezioni o Attività che cadono nello stesso periodo.

### Prenotazione: da Pianificata a Prenotata

#### Proprietà richieste
* Tipo
* Evento Associato
* Atleta
* Istruttore

#### Requisiti
* la lezione deve essere Pianificata.
* L'Atleta non deve essere impegnato in altre Lezioni o Sessioni di Corso che cadono nello stesso periodo.
* L'istruttore non deve essere impegnato in altri Corsi, Lezioni o Attività che cadono nello stesso periodo.

### Completamento: da Prenotata a Completata

#### Proprietà richieste
* Tipo
* Evento Associato
* Istruttore
* Atleta

#### Requisiti
* la lezione deve avere lo stato Prenotata.
* la lezione deve avere l'atleta.
* la lezione deve avere l'istruttore con lo stato attivo.

### Annullamento: da Prenotata o Pianificata a Annullata (Staff o Atleta)

#### Proprietà richieste
* Tipo
* Evento Associato
* Istruttore
* Atleta

#### Requisiti
* la lezione deve avere lo stato Pianificata o Prenotata.

## Modifica di una Lezione Individuale
In una lezione in stato di Bozza è possibile modificare le seguenti proprietà:
* Istruttore
* Tipo di lezione

In una lezione in stato Pianificata è possibile modificare le seguenti proprietà:
* Istruttore

In una lezione in stato Prenotata è possibile modificare le seguenti proprietà:
* Istruttore

Una lezione in stato Completata o Cancellata (su richiesta dello Staff o dell'Atleta) non può essere modificata.

## Eliminazione di una Lezione Individuale.
Le lezioni in stato Bozza possono essere eliminate.

***
### Argomenti Correlati
* [Caratteristiche delle lezioni individuali](caratteristiche-delle-lezioni-individuali)
* [Aggiunta di una lezione individuale](aggiunta-di-una-lezione-individuale)
* [Gestione di una lezione individuale](gestione-di-una-lezione-individuale)