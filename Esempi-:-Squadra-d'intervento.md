Seguono una serie di esempi nell'ambito del processo di collaborazione delle squadre d'intervento come i Vigili del Fuoco, la Croce Rossa, etc.

[Pianificazione della disponibilita'](#pianificazione)<br>
[Risposta alla chiamata di emergenza](#intervento)<br>
[Notifica via SMS o Email](#notifica)<br>
[Pianificazioni di turni con il tabellone](#tabellone)<br>
[Gestione fogli di reperibilita'](#foglio)<br>
[Gestione del livello di carburante nei mezzi](#mezzi)<br>
***

<a name="pianificazione"/>

# Pianificazione della disponibilita' 

Ai fini di una migliore collaborazione ed organizzazione, 
le squadre pianificano la disponibilita' delle proprie risorse utilizzando
un cosidetto **foglione** o **listone**, cioe' uno spreadsheet (e.g. Excel, Google Sheet...) che
definisce non solo i **turni**, ma anche le variazioni che includono
**sostituzioni**, **ferie**, **trasferte**, etc. Questa soluzione consuma molto tempo
sia in termini di aggiornamento manuale che di comunicazione alle risorse della squadra, 
tipicamente effettuata con telefonate o servizi di messaggistica come WhatsApp.

La funzione Calendario di RealTeam permette di definire i turni periodici
nella fase iniziale di configurazione. In seguito, i singoli utenti o risorse di squadra 
inseriscono variazioni per segnalare periodi di disponibilita' o assenza 
che abbiano **precedenza sui turni**, come sostituzioni, ferie, etc. 
RealTeam gestisce automaticamente il passaggio da turni predefiniti a
periodi di disponiblita' pianificati, mostrando le transizioni sulla
**Dashboard in tempo reale**. Inoltre, quando avviene una transizione,
gli utenti (solo quelli interessati!) possono essere avvisati via Email o SMS.

Il risultato e' un processo collaborativo piu' semplice, consistente e focalizzato
che genera maggiore trasparenza di comunicazione e risparmio di tempo di gestione.

<a name="intervento"/>

# Risposta alla chiamata di emergenza 

In assenza d'intervento il personale operativo non esegue azioni particolari e la RealTeam Dashboard in sede mostra la disponibilita' delle risorse in base ai turni e le pianificazioni del calendario. Appena arriva una chiamata, il vigile di turno mette in atto la seguente procedura utilizzando il proprio smartphone:

1. **controlla** la situazione della sede: la _Caserma_ fornisce un conteggio delle risorse disponibili e presenti, mentre la _Dashboard_ indica chi e' disponibile o meno
2. in base al numero di disponibili e presenti **decide** di recarsi in sede segnalando lo stato _InArrivo_ e poi _Presente_ appena arrivato in sede 
3. dalla sede un coordinatore vede **in tempo reale** la disponibilita' e mobilitazione delle risorse e decide chi puo' andare in **intervento** e se ulteriori risorse devono essere allertate
4. una volta l'intervento e' completato il **coordinatore** ristabilisce lo stato di disponibilita' normale

Le applicazioni RealTeam _Mobile_ e _Dashboard_ permettono alla squadra di ottimizzare la risposta alle chiamate di emergenza, riducendo telefonate, comunicazioni concitate, stress e concentrandosi totalmente sulle attivita` critiche.

<a name="notifica"/>

# Notifica via SMS o Email 

I messaggi SMS raggiungono gli smartphones via rete celluare e possono dare un supporto valido ed economico come funzione di allertamento primaria o secondaria, cioe' nel caso un sistema di allerta (e.g. cerca persone) sia gia' in uso. I messaggi email danno un valido supporto a funzioni di comunicazione meno critiche ma comunque utili. RealTeam puo' mandare messaggi SMS o email in base a vari criteri, per esempio:

1. **Allerta chiamata**: quando arriva una chiamata di emergenza, un bottone sulla dashboard permette di inviare SMS istantaneamente a vari utenti, per esempio a tutti i disponibili. Gli utenti configurano lo smartphone in modo da identificare chiaramente la chiamata di emergenza.
2. **Avviso di disponibilita'**: quando un utente diventa disponibile come da pianificazione nel calendario un SMS o email lo avvisa automaticamente cosi' l'utente si prepara in modo efficace al periodo di disponibilita'.
3. **Avviso di rifornimento**: quando il livello di carburante di un mezzo raggiunge un quarto o la riserva un SMS avvisa le risorse responsabili del rifornimento.

<a name="tabellone"/>

# Pianificazioni di turni con il tabellone 

Il Tabellone è l’applicazione creata per la semplificazione delle pianificazioni di turni diurni e notturni, che mostra i ruoli occupati dagli utenti di ogni singolo giorno del mese selezionato. 
Questa nuova funzionalità cerca di rispecchiare in modo preciso la tabella cartacea utilizzata nei distaccamenti, mostrando per colonna i ruoli e nelle righe i giorni del mese, mentre per ogni cella la tabella indicherà il nome degli utenti e la fascia oraria del turno di prenotazione, permettendo così di avere una visione completa e chiare delle pianificazioni fatte nel mese, riuscendo anche ad individuare immediatamente i ruoli non ancora coperti.

<div align="center">
<a href="https://realteamorg.github.io/screen/tabellone/tabellone.png">
  <img src="https://realteamorg.github.io/screen/tabellone/tabellone.png" align="center" width="200" title="Tabellone Mobile">
</a>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://realteamorg.github.io/screen/tabellone/tabellone.landscape.png">
  <img src="https://realteamorg.github.io/screen/tabellone/tabellone.landscape.png" align="center" width="400" title="Tabellone Mobile Landscape" >
</a>
<br><br>Clicca un'immagine per ingrandire
</div>


### Come aprire il tabellone
Per venire incontro all’esigenza di distinguere le pianificazioni notturne da quelle diurne, sono state crete due voci nel menu di RealTeam per accedere al Tabellone ma con le medesime configurazioni:
 - **Turni Diurni:** configurato per mostrare/prenotare prenotazione in fascia oraria diurna (es. dalle 6:00 alle 22:00)
 - **Turni Notturni:** configurato per mostrare/prenotare prenotazione in fascia oraria notturna (es. dalle 22:00 alle 6:00 del giorno successivo)

<div align="center">
<a href="https://realteamorg.github.io/screen/tabellone/tabellone.menu.png">
  <img src="https://realteamorg.github.io/screen/tabellone/tabellone.menu.png" align="center" width="200" title="Tabellone Mobile menu">
</a>
<br><br>Clicca un'immagine per ingrandire
</div>


### Cambiare mese di visualizzazione
Ad ogni apertura del Tabellone, verranno mostrare le pianificazioni del mese corrente, qualora si volesse cambiare il mese di visualizzazione, lo so può fare selezionando la casella del mese (in alto) e selezionare il mese desiderato dalla lista che comparirà.


### Zoom e linee guida
Per facilitare la consultazione e navigazione all’interno della tabella con i dispositivi mobile, sono state create funzionalità come:
 - **Zoom:** Si può ingrandire o rimpicciolire la tabella a proprio piacimento con i due pulsanti “+” e “- “disposti in cima alla tabella
 - **Line guida:** È possibile evidenziare un’intera riga e/o un’intera colonna, cliccando rispettivamente sul numero del giorno e/o sul nome del ruolo. Per deselezionare è sufficiente compiere nuovamente la stessa azione per selezionare. Pianificazione

<div align="center">
<a href="https://realteamorg.github.io/screen/tabellone/tabellone.lineeGuida.png">
  <img src="https://realteamorg.github.io/screen/tabellone/tabellone.lineeGuida.png" align="center" width="200" title="Tabellone Mobile Linee Guida e Zoom ">
</a>
<br><br>Clicca un'immagine per ingrandire
</div>


### Pianificazione e dettagli
Si possono effettuare pianificazioni cliccando sulle celle libere (indicante con il segno “-“), tranne che nei giorni passati dove il sistema li riconosce evidenziandoli in grigio scuro.
Una volta effettuato il click, verrà mostrata una successiva schermata, in cui riepiloga il ruolo di prenotazione scelto, e permette di specificare data ed intervallo orario in cui si desidera pianificarsi.  

**ATTENZIONE**
 - Ricordiamo che l’intervallo orario selezionabile, è vincolato al tipo di configurazione prevista per lo specifica tabellone aperto.
   - _Es. Se si sceglie il tabellone diurno, si possono effettuare solo prenotazioni che andranno dalle ore 6 fino alle ore 22._
 - Non si possono effettuare prenotazioni che si sovrappongono (in termini di data e ora), con altre prenotazioni precedentemente effettuate.
Per eliminare la pianificazione, l’utente dovrà selezionare la cella con il suo nome e confermare per l’eliminazione del turno, mentre se si seleziona la cella in cui è stata effettuata una prenotazione di un compagno di squadra, si avrà la possibilità di consultarne i dettagli.

<div align="center">
<a href="https://realteamorg.github.io/screen/tabellone/tabellone.popUpAdd.png">
  <img src="https://realteamorg.github.io/screen/tabellone/tabellone.popUpAdd.png" align="center" width="200" title="Tabellone Mobile - prenotazione">
</a>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://realteamorg.github.io/screen/tabellone/tabellone.popUpInfo.png">
  <img src="https://realteamorg.github.io/screen/tabellone/tabellone.popUpInfo.png" align="center" width="200" title="Tabellone Mobile - Informazioni sulla prenotazione" >
</a>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://realteamorg.github.io/screen/tabellone/tabellone.popUpDelate.png">
  <img src="https://realteamorg.github.io/screen/tabellone/tabellone.popUpDelate.png" align="center" width="200" title="Tabellone Mobile - Eliminazione di una pianificazione" >
</a>
<br><br>Clicca un'immagine per ingrandire
</div>

<a name="foglio"/>

# Gestione fogli di reperibilita'

Alcune squadre di intervento utilizzano il foglio di reperibilita' per comunicare alla centrale o sala operativa quali operatori e risorse sono disponibili per gli interventi. Tipicamente questo foglio viene compilato manualmente dai capisquadra all'inizio di ogni turno e inviato alla centrale via email o fax. RealTeam include una funzione di reporting che permette di generare il foglio di reperibilita' in modo automatico in base alla disponibilita' pianificata. I reports possono includere qualunque informazione gestita dalla piattaforma come la situazione di operativita', le pianificazioni di calendario, etc. Una volta generati i reports vengono inviati ai destinatari via email e archiviati online, cosi' sono sempre accessibili ai responsabili e amministratori della squadra. Sotto un esempio del foglio di reperibilita' utilizzato dal distaccamento di Maletto, CA.

<div align="center">
<a href="https://realteamorg.github.io/screen/foglio.png">
  <img src="https://realteamorg.github.io/screen/foglio.png" align="center" width="500" title="Foglio di reperibilita' ">
</a>
<br><br>Clicca un'immagine per ingrandire
</div>

<a name="mezzi"/>

# Gestione del livello di carburante nei mezzi 

E' importante che i mezzi di soccorso di una squadra d'intervento siano sempre pronti per le emergenze, il che vuol dire riforniti di carburante (anche di acqua nel caso delle auto pompe). Inoltre non e' sempre possibile rifornire il mezzo dopo ogni intervento. Serve quindi un sistema che permetta a chi rientra in sede di registrare il livello di carburante e comunicare la necessita' di rifornimento. RealTeam puo' gestire e monitorare un parco mezzi in modo semplice ed efficace, per esempio:

1. **Registrazione livello**: un autista registra il livello di carburante dal suo smartphone al rientro in sede.
2. **Monitoraggio mezzi**: la dashboard mostra il livello di carburante dei mezzi.
3. **Avviso di rifornimento**: quando il livello di carburante di un mezzo raggiunge un quarto o la riserva un SMS avvisa le risorse responsabili del rifornimento.

<a name="tipologia"/>

# Tipi di processi di coordinamento

Dopo vari anni di collaborazione e supporto alle squadre di intervento dei vigili del fuoco volontari sul territorio italiano possiamo identificare 3 fondamentali tipologie dei processi di collaborazione utilizzati:

1. gestione operativa in tempo reale (treviglio)
2. gestione pianificata (maletto, gazzaniga)
3. gestione mista con allertamento e integrazione a livello comando (lodi)


