[Come si comunica il proprio stato operativo alla centrale?](#operativo)<br>
[Come si pianifica la disponibilita' col calendario?](#calendario)<br>
[Come si pianifica una sostituzione?](#sostituzione)<br>
[Come posso accettare la chiamata con un click?](#chiamata)<br>
[Come si utilizza RealTeam Habitat per il Comune di Endine Gaiano?](#Endine)<br>
[Come si cambia la squadra di una risorsa?](#cambio-squadra)<br>
***

<a name="operativo"></a>
### Come si comunica il proprio stato operativo alla centrale?
Questa e' la funzionalita' piu' semplice ed intuitiva della app RealTeam Mobile. Permette agli operatori di comunicare in tempo reale la propria disponibilita', presenza o assenza al distaccamento e alla sala operativa. 

* Da smartphone aprire il menu (barra nera in alto) e cliccare _Stato_
* La pagina mostra lo stato corrente, e.g. _Fuori Turno_ oppure _Presente_, e una serie di azioni possibili
* Cliccare l'azione desiderata, e.g. _Entra in Sede_, _Diventa Assente_, etc...
* La pagina mostra ora il nuovo stato operativo e la dashboard in centrale viene aggiornata istantaneamente
* Questi passaggi possono essere ripetuti come si vuole per entrare nello stato desiderato

Come visto sopra la comunicazione degli stati operativi e' semplicissima, basta un click. Da notare che gli stati operativi sono gestiti manualmente dallo smartphone, quindi uno stato operativo non cambia finche' non si clicca una azione o si ritorna alla gestione automatica degli stati dal calendario. Per tornare alla gestione automatica si utilizza l'azione _Torna a Calendario_.
***

<a name="calendario"></a>
### Come si pianifica la disponibilita' col calendario?
Ogni utente utilizza il calendario personale per indicare periodi di disponibilita' o assenza. Per esempio, si puo' pianificare un turno festivo da autista oppure un'assenza di 2 settimane per ferie. Il calendario su utilizza come segue:

* Da smartphone aprire il menu (barra nera in alto) e cliccare _Il mio calendario_
* La Mobile app mostra un bottone _Aggiungi_ e la lista di pianificazioni future
* Clicca _Aggiungi_ per programmare un nuovo periodo di disponibilita' o assenza
* Seleziona lo stato pianificato desiderato, e.g. _Vigile Pianificato_ oppure _Assente Pianificato_
* Seleziona giorno e ora di inizio e giorno e ora di fine
* Scrivi una nota che verra' mostrata sulla dashboard durante il periodo indicato insieme allo stato pianificato
* Clicca _Aggiungi_ per confermare e inserire la pianificazione nel calendario

Notare che la pianificazione verra' mostrata nella dashboard in tempo reale durante il periodo indicato, quindi se e' nel futuro non si vede finche' non si raggiunge il giorno e ora di inizio. Quando si raggiunge l'inizio pianificato la dashboard mostra lo stato pianificato e la nota corrispondente a patto che l'utente non si trovi in uno stato operativo gestito manualmente. Per mostrare lo stato pianificato si utilizza l'azione _Torna a Calendario_.

Per rimuovere una pianificazione si torna al _Il mio calendario_, si individua il periodo pianificato nella lista delle pianificazioni mostrata sotto il bottone _Aggiungi_ e si clicca il bottone rotondo con la _X_.
***

<a name="sostituzione"></a>
### Come si pianifica una sostituzione? 
La funzione di _Sostituzione_ permette all'utente loggato (**sostituito**) di farsi sostituire da un altro utente (**sostituente**), definendo il periodo e lo stato utilizzato dal sostituente. La _Sostituzione_ aggiorna il calendario di entrambi gli utenti con una nota descrittiva.

* Da smartphone aprire il menu (barra nera in alto) e cliccare _Sostituzione_ (se _Sostituzione_ non e' visibile contattare l'amministratore)
* Scegliere lo stato del **sostituito** (questa opzione e' assente se lo stato e' gia' definito)
* Scegliere lo stato del **sostituente** (questa opzione e' assente se lo stato e' gia' definito)
* Scegliere giorno e ora di inizio
* Scegliere giorno e ora di fine
* Aggiungi

Una volta completata la sostituzione i calendari dei due utenti mostrano i periodi pianificati di assenza per il **sostituito** e disponibilita' per il **sostituente**. Nel caso la funzione di notifica sia stata configurata un SMS o email sono inviati al **sostituente** per confermare la sostituzione.
***

<a name="chiamata"></a>
### Come posso accettare la chiamata con un click? 
Si deve configurare una nuova icona del browser su smartphone come segue:
* Uscire dalla app premendo il tasto _Esci_ dal menu, tornando alla pagina  di login
* Inserire il link all'applicazione Mobile con il parametro _azione_ come sotto
  * `http://realteam.it/<link mobile app>?azione=<azione>`
  * chiedete all'amministratore per i valori corretti di `<link mobile app>` e `<azione>`
  * ricaricare la pagina di login e verificare che il link e' corretto
* Salvare la nuova icona su smartphone con un nome appropriato, e.g. _RealTeam Accetta Chiamata_
* Effettuare il login
* Ora, se l'utente e' in uno stato che permette l'azione _AccettaChiamata_, quando si clicca sulla nuova icona si va direttamente allo stato _In Arrivo_
* Si puo' continuare ad utilizzare l'applicazione Mobile
***

<a name="Endine"></a>
### Come si utilizza RealTeam Habitat per il Comune di Endine Gaiano? 
- dallo smartphone utilizzare Chrome o Safari e visitare la pagina sotto
  - <a href="http://realteam.it/acendine/habitat/" target="blank">http://realteam.it/acendine/habitat</a>
- seguire **[Registrazione Utente]** per registrare le proprie informazioni
- sulla pagina di Login inserire le credenziali e cliccare Accedi
- la app mostra la lista degli eventi del giorno programmati dal comune
- toccando la barra nera in alto potete accedere al menu di Habitat che include la raccolta differenziata
- non usate Esci per mantenere il collegamento ed evitare di accedere ancora
- potete salvare la pagina come icona sul telefono per facilitare accessi futuri
- riceverete inoltre una notifica via email nei seguenti casi:
  - quando la differenziata va preparata in strada
  - quando inizia un evento programmato dal comune
***

<a name="cambio-squadra"></a>
### Come si cambia la squadra di una risorsa?
Esempio pratico: Voglio spostare la risorsa Elia dalla squadra A alla squadra B
- accedere alla Admin app
- accedere alla sezione `Oggetti`
- in corrispondenza della risorsa `Elia` cliccare il bottone della matita
   - nel campo `Squadra` sostituire `A` con `B`
   - nel campo `JSON` sostituire `"squadra":"A"` con `"squadra":"B"`
- infine cliccare il bottone di spunta per confermare le modifiche
- si possono verificare le modifiche accendendo alla app del Calendario


Buon utilizzo!