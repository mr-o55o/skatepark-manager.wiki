### Installazione
To-do (ma no il wiki, proprio la procedura di installazione è to-do!)

***

### Configurazione
La configurazione dell'applicazione è contenuta nei due file:
* **[app-directory]/config/app.php** - contiene gli elementi di configurazione propri di Cakephp (DB string, smtp server, locale, etc.), si rimanda alla documentazione di cakephp per approfondimenti ([Cakephp 3.0 Configuration](https://book.cakephp.org/3.0/en/development/configuration.html)).
* **[app-directory]/config/custom.php** - contiene gli elementi di configurazione specifici per l'applicazione ([custom.php su master](https://github.com/mr-o55o/skatepark-manager/blob/master/config/custom.php)).

## Principali elementi di configurazione custom
### Elemento _roles_
Mappatura degli id dei ruoli predefiniti.
### Elemento _lesson_edition_statuses_
Mappatura degli id dei possibili stati di una lezione individuale.
### Elemento _activity_statuses_.
Mappatura degli id dei possibili stati di una attività.
### Elemento _purchased_lesson_edition_statuses_
Mappatura degli id dei possibili stati di un pacchetto di lezioni acquistato.
### Elemento _topics_
Elenco delle aree in cui sono suddivise le funzionalità dell'applicazione.
### Elemento _main_nav_
Mappatura delle action che compongono i menu di navigazione nelle differenti aree.