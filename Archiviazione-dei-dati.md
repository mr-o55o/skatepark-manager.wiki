Al termine di ogni stagione è necessario preparare il database a poter ricevere i dati della stagione successiva archiviando quelli della stagione corrente.

Vengono quindi spostati in tabelle "archivio" (chiamate con la forma: archive_[table_name]), i dati delle seguenti tabelle:

* events
* lesson_editions
* purchased_lesson_editions_bundles
* activities
* activity_users
* courses
* course_subscriptions
* course_sessions
* course_sessions_trainers
* course_sessions_partecipants

Questi dati sono accessibili in sola lettura attraverso apposite funzionalità di elenco e visualizzazione dettagli.

Stante l'estrema pericooisità della funzione di archiviazione, questa deve essere opportunamente protetta da usi impropri.