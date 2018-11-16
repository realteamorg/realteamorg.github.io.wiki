# RealTeam 1.10 - Ottobre 2018
1. Dashboard a posizionamento assoluto con layout e rendering degli oggetti dedicato
2. Amministrazione semplificata di utenti e oggetti

# RealTeam 1.9 - Giugno 2018
1. restrizione degli stati pianificabili da calendario in base al ruolo utente
2. visualizzazione di gruppi di oggetti nella dashboard
3. nuova funzione tabellone per la mobile app semplifica le prenotazioni dei turni
4. analisi del tempo speso in vari stati nella mobile app
### 5. Tabellone mobile 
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


# RealTeam 1.8 - Marzo 2018
1. integrazione con Telegram per messaggistica in tempo reale
2. registrazione della storia delle transizioni e del tempo speso in ogni stato

# RealTeam 1.7 - Gennaio 2018
1. applicazione habitat per amministrazioni comunali
2. registrazione utenti
3. notifica automatica per cambiamenti di stato
4. segnalazioni utente
5. restrizione delle azioni dell'utente in base a ruolo
6. ruoli e privilegi per applicazione
7. miglioramento generale del sistema di allertamento e notifica
   - feedback alla dashboard
   - filtro utenti
   - sostituzione keywords
8. processo collaborativo di riferimento per vigili del fuoco basato su ruoli e partenze

# RealTeam 1.5 - Aprile 2017

### 1. Livelli di coordinamento

Quando una squadra (e.g. distaccamento di Vigili del Fuoco) utilizza RealTeam puo' decidere di partecipare alla gestione coordinata a livello centrale, in cui le informazioni da varie squadre indipendenti vengono aggregate in una sede operativa centrale (e.g. **Sala Operativa**). In questo modo, gli operatori della sede centrale che coordinano il lavoro di piu' squadre prendono decisioni operative non solo in base alla struttura statica delle squadre e dei ruoli del personale, ma anche sul loro stato e azioni dinamiche comunicate da RealTeam in tempo reale.

Alcune nuove funzioni permettono l'aggregazione e l'**integrazione delle statistiche eterogenee** dei distaccamenti in una unica Dashboard per la sala operativa:
1. **Normalizzazione del processo collaborativo**: gli stati, ruoli, azioni, etc. usati a livello di squadra sono mappati ad un modello e terminologia comuni usato a livello centrale. 
2. **Comunicazione tra i server RealTeam**: i server di squadra comunicano le variazioni di stato al server centrale in tempo reale.

Questa architettura distribuita a server indipendenti e comunicanti permette alle squadre di attivarsi in modo incrementale e alla sede centrale di ricevere aggiornamenti sulla disponibilita` delle risorse delle squadre in tempo reale.

<div align="center">
<a href="https://realteamorg.github.io/screen/salaoperativa.dashboard.caposquadra.png">
  <img src="https://realteamorg.github.io/screen/salaoperativa.dashboard.caposquadra.png" align="center" width="200" title="Dashboard Sala Operativa">
</a>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://realteamorg.github.io/screen/salaoperativa.architettura.png">
  <img src="https://realteamorg.github.io/screen/salaoperativa.architettura.png" align="center" width="300" title="Architettura distribuita" >
</a>
<br>Clicca un'immagine per ingrandire
</div>

### 2. Analisi del rendimento

La mole di dati raccolti da RealTeam durante tutte le attivita' operative e di pianificazione puo' essere utilizzata per analizzare molti aspetti del processo collaborativo e trovare risposte a domande quali per esempio:

1. quali risorse sono maggiormente disponibili rispetto ad  altre?
2. quanto tempo viene speso in intervento?
3. qual'e il livello di presenza media di risorse in sede?

Le riposte a queste domande (e molte altre) permettono di valutare il rendimento di risorse e squadre e di formulare strategie di **ottimizzazione del processo collaborativo**. La base di dati relazionale RealTeam si puo` utilizzare con strumenti standard di business intelligence per generare dati e reportistica di supporto all'analisi del rendimento, sia mirata al singolo distaccamento che generalizzata a piu' distaccamenti. Seguono due esempi tratti dall’analisi dei dati reali di un cliente RealTeam nei primi mesi del 2017: valutazione comparativa della disponibilita' in ore e classifica assoulta della disponibilita' in ore.

<div align="center">
<a href="https://realteamorg.github.io/screen/analisi.ore.png">
  <img src="https://realteamorg.github.io/screen/analisi.ore.png" align="center" width="250" title="Valutazione comparativa">
</a>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://realteamorg.github.io/screen/analisi.ore.totali.png">
  <img src="https://realteamorg.github.io/screen/analisi.ore.totali.png" align="center" width="300" title="Classifica assoluta (pareto chart)" >
</a>
<br>Clicca un'immagine per ingrandire
</div>

# RealTeam 1.4 - Febbraio 2017

### 1. Analisi della disponibilita'

Una nuova funzione della Dashboard Analitica permette di selezionare la vista desiderata. Oltre alla vista per oggetti introdotta in RealTeam 1.3, la **vista per stati** mostra le risorse raggruppate per stato nel periodo scelto, giorno, settimana o mese. I gruppi di risorse cambiano dinamicamente nel tempo. Per esempio, si vede come gli equipaggi necessari per rispondere alle chiamate di intervento si formano, quali ruoli sono coperti e quali ancora mancano nella pianificazione della partenza. La figura mostra un esempio dove si vedono le partenze programmate sul periodo settimanale per Mercoledi, Giovedi e Venerdi... la partenza di Mercoledi e' completa mentre alcuni ruoli sono ancora scoperti per Giovedi e Venerdi.

La nuova funzione **Analitica Mobile** permette di vedere la disponibilita' di tutte le risorse dallo smartphone e quindi di pianificare la propria disponibilita' in modo piu' preciso senza dover ricorrere alla Dashboard Analitica per PC. Rispetto alla Analitica PC, la funzionalita' e' molto semplificata e adattata all'uso da smartphone, come mostrato nella figura.

<div align="center">
<a href="https://realteamorg.github.io/screen/analitica.partenze.png">
  <img src="https://realteamorg.github.io/screen/analitica.partenze.png" align="center" width="350" title="Vista  Partenze">
</a>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://realteamorg.github.io/screen/analitica.mobile.png">
  <img src="https://realteamorg.github.io/screen/analitica.mobile.png" align="center" width="100" title="Analitica Mobile" >
</a>
<br>Clicca un'immagine per ingrandire
</div>

### 2. Allerta intelligenti
Un allerta intelligente si adatta alle esigenze di varie tipologie di squadre e utenti. RealTeam 1.4 invia SMS e email a gruppi di utenti in base al loro stato. Inoltre, ogni utente sceglie il metodo preferito di notifica. Nell'esempio reale di squadra d'intervento mostrato in figura, la Dashboard per PC mostra un'allerta di Prima Squadra e di Seconda Squadra. L'allerta Prima Squadra invia SMS ai vigili in prima squadra e presenti. L'allerta Seconda Squadra invia SMS ai vigili in seconda squadra e disponibili. Tutti gli altri vigili non sono allertati. RealTeam 1.4 permette di configurare molte strategie di allertamento a seconda delle necessita' della squadra.

<div align="center">
<a href="https://realteamorg.github.io/screen/allerta.dashboard.png">
  <img src="https://realteamorg.github.io/screen/allerta.dashboard.png" align="center" width="350" title="Allerta da Dashboard">
</a>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://realteamorg.github.io/screen/allerta.iphone.jpg">
  <img src="https://realteamorg.github.io/screen/allerta.iphone.jpg" align="center" width="130" title="Allerta iphone">
</a>
<br>Clicca un'immagine per ingrandire
</div>

### 3. Altre novita' funzionali
* La sostituzione Mobile invia la notifica automatica via SMS agli utenti coinvolti
* Lo stato Mobile mostra suggerimento utente in base allo stato
* Lo stato Mobile mostra la nota dal calendario
* Tooltip nei titoli delle viste analitiche con data e ora
* Esclusione di stati non desiderati dalle viste analitiche
* Riconnessione automatica della Dashboard in caso di problemi di rete o server

# RealTeam 1.3 - Dicembre 2016
### 1. Analisi della disponibilita'
La Dashboard Analitica e' stata migliorata con funzioni per analizzare la disponibilita' a medio e lungo termine. L'utente sceglie il periodo di analisi, cioe' Istante, Giorno, Settimana o Mese, e la Dashboard adatta la visualizzazione della disponibilita' pianificata nel calendario al periodo scelto. Questo tipo di analisi e reportistica e' molto diffuso in vari tipi di processi collaborativi.

<div align="center">
<a href="https://realteamorg.github.io/screen/analitica.giorno.png">
  <img src="https://realteamorg.github.io/screen/analitica.giorno.png" align="center" width="200" title="Giorno">
</a>
&nbsp;
<a href="https://realteamorg.github.io/screen/analitica.settimana.png">
  <img src="https://realteamorg.github.io/screen/analitica.settimana.png" align="center" width="200" title="Settimana" >
</a>
&nbsp; 
<a href="https://realteamorg.github.io/screen/analitica.mese.png">
  <img src="https://realteamorg.github.io/screen/analitica.mese.png" align="center" width="220" title="Mese" >
</a>
<br>Clicca un'immagine per ingrandire
</div>

### 2. Supporto di applicazioni multiple
Con le applicazioni multiple un cliente puo' gestire processi collaborativi di varie tipologie. Per esempio, una squadra di vigili del fuoco implementa la gestione degli interventi e dei turni come applicazione primaria e la gestione dei mezzi come applicazione secondaria. Un vigile passa dalla gestione del proprio stato alla gestione dello stato dei mezzi con un semplice click. In un altro esempio, un reparto di ospedale gestisce non solo i turni (guardie) e la disponibilita' del personale ma anche lo stato delle degenze (letti e pazienti). Processi collaborativi diversi vengono gestiti e integrati utilizzando lo stesso paradigma operativo a vantaggio degli utenti la cui esperienza e' semplificata. 

<div align="center">
<a href="https://realteamorg.github.io/screen/mezzi.processo.png">
  <img src="https://realteamorg.github.io/screen/mezzi.processo.png" 
   align="center" width="300" title="Applicazione Mezzi">
</a>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://realteamorg.github.io/screen/letti.gestione.png">
  <img src="https://realteamorg.github.io/screen/letti.gestione.png" 
    align="center" width="300" title="Applicazione Degenze" >
</a>
<br>Clicca un'immagine per ingrandire
</div>

### 3. Funzioni amministrative
Gli utenti con privilegi amministrativi hanno la possibilita' di selezionare un qualunque oggetto del processo collaborativo e modificarne lo stato operativo e pianificato da smartphone. Per esempio, un vigile gestisce lo stato e il calendario di qualunque mezzo... ma puo` anche gestire lo stato e il calendario di altri vigili.

# RealTeam 1.2 - Settembre 2016
* Calendario degli stati predefiniti
* Configurazione di stati predefiniti nel calendario
* Azioni predefinite del calendario gestite automaticamente dal sistema
* Dashboard amministrativa permette di eseguire azioni su qualsiasi utente in tempo reale
* Dashboard analitica per l'analisi del calendario
* Gestione del calendario da PC
* Granularita` flessibile degli intervalli nel calendario, e.g. 15 min, 30 min, 60 min, etc...
* Introduzione di ruoli e privilegi
* Azione automatica da smartphone per accettare chiamata con un click
* Supporto di utenti non operativi

# RealTeam 1.1 - Luglio 2016
* Calendario degli stati pianificati
* Stati pianificati creati dagli utenti nel calendario
* Azioni pianificate del calendario gestite automaticamente dal sistema
* Sostituzione di stati pianificati tra due utenti
* Raggruppamento degli utenti in squadre
* Visualizzazione della situazione delle squadre riassuntiva e dettagliata da smartphone
* Introduzione di utenti e massimo numero di connessioni in tempo reale per utente
* Dashboard mostra tooltips con dettagli sulla durata degli stati del calendario
* Dashboard mostra note dagli stati pianificati degli utenti, e.g. sostituzione, ferie, etc...

# RealTeam 1.0 - Maggio 2016
* Applicazione mobile con azioni di stato da smartphone
* Supporto di stati operativi modificati manualmente dagli utenti
* Dashboard visualizza cambiamenti di stato da PC in tempo reale
* Configurazione flessibile di utenti, stati e azioni
* Configurazione dell'ordine di visualizzazione di utenti, stati e azioni
