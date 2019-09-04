# Installazione
To-do

***

# Configurazione
La configurazione dell'applicazione è contenuta nei due file:
* **[app-directory]/config/app.php** - contiene gli elementi di configurazione propri di Cakephp (DB string, smtp server, locale, etc.), si rimanda alla documentazione di cakephp per approfondimenti.
* **[app-directory]/config/custom.php** - contiene gli elementi di configurazione specifici per l'applicazione.

## Elementi di configurazione custom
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
Mappatura dei controller e delle action che compongono i menu di navigazione nelle differenti aree.