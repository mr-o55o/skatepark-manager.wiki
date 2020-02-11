## Possibili stati di una lezione individuale:
* Bozza
* Pianificata
* Prenotata
* Completata
* Annullata dallo staff
* Annullata su richiesta dell'atleta

## Creazione di una Lezione Individuale
Una Lezione individuale può essere creata come Bozza o come Pianificata (fornendo anche la proprietà Evento), in entrambi i casi occorre l'attributo tipo di lezione.

## Passaggi di stato
### Pianificazione: da Bozza a Pianificata
Valorizza la proprietà Evento Associato.
* La lezione deve essere in bozza.

### Prenotazione: da Pianificata a Prenotata
Valorizza la proprietà Atleta, verificando che non sia impegnato in altre Lezioni o Corsi che si svolgono nello stesso periodo.
* la lezione deve essere Pianificata.

### Completamento: da Prenotata a Completata
* la lezione deve avere lo stato Prenotata.
* la lezione deve avere l'atleta.
* la lezione deve avere l'istruttore con lo stato attivo (che non sia impegnato in altre attività nello stesso periodo).

### Annullamento: da Prenotata o Pianificata a Annullata (Staff o Atleta)
* la lezione deve avere lo stato Pianificata o Prenotata.

## Modifica di una Lezione Individuale
In una lezione in stato di Bozza, Pianificata e Prenotata, è possibile modificare le seguenti proprietà:
* Istruttore

## Eliminazione di una Lezione Individuale.
Le lezioni in stato Bozza possono essere eliminate.

***
### Argomenti Correlati
* [Caratteristiche delle lezioni individuali](caratteristiche-delle-lezioni-individuali)
* [Aggiunta di una lezione individuale](aggiunta-di-una-lezione-individuale)
* [Gestione di una lezione individuale](gestione-di-una-lezione-individuale)