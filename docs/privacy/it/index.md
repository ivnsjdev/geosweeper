# Informativa sulla privacy per GeoSweeper

**Data di entrata in vigore:** 7 dicembre 2026

**Ultimo aggiornamento:** 8 dicembre 2026

## La versione breve

GeoSweeper non raccoglie, trasmette, vende né condivide alcuna informazione personale. Ogni
tabellone a cui giochi, ogni impostazione che scegli e ogni paese che hai completato
vengono memorizzati solo sul tuo dispositivo. Nulla ci viene inviato, e non c'è nemmeno un
account da creare. GeoSweeper si collega a qualcosa solo in tre casi: StoreKit che comunica
con Apple quando effettui o ripristini un acquisto, un controllo giornaliero sull'App Store
per verificare se esiste una versione più recente di GeoSweeper, e le pagine che apri
deliberatamente da un link all'interno dell'app (questo sito, l'App Store o le pagine
legali di Apple). Tutti e tre i casi sono descritti più avanti, e nessuno di essi
trasporta i tuoi progressi né alcun identificativo che ti riguardi. I due promemoria che
GeoSweeper può inviare sono programmati sul tuo dispositivo e non passano mai da un server.

## Chi siamo

GeoSweeper è sviluppato da Ivan Cayabyab. Le domande su questa informativa o sull'app
possono essere inviate a ivnsjdev@gmail.com.

## Cosa memorizza l'app e dove

Tutto ciò che segue risiede solo sul tuo dispositivo, in uno di tre posti: `UserDefaults`
(piccoli valori di impostazione), file JSON nella cartella Application Support dell'app,
oppure database SQLite locali.

| Cosa | Archiviazione principale | Inviato automaticamente a noi? |
|---|---|---|
| Impostazioni di visualizzazione — tema del tabellone, colore neon, effetto esplosione, suono dell'esplosione, proiezione della mappa (globo o piatta), difficoltà della mappa (Normal o Expert), difficoltà di Infinite Tower (Normal o Expert), suono e feedback aptico attivati/disattivati | `UserDefaults` | No |
| Lingua che hai scelto all'interno dell'app | `UserDefaults` | No |
| L'ultima modalità a cui hai giocato, e quali schermate di benvenuto e di spiegazione del gioco hai già visto | `UserDefaults` | No |
| L'ultimo paese che hai iniziato su ciascuna mappa, così che la scorciatoia **Continue** possa riportarti lì | `UserDefaults` | No |
| La dimensione del tabellone e la difficoltà che hai scelto per ultime nella modalità Classic | `UserDefaults` | No |
| Progressi di Reverse Minesweeper — quali puzzle hai aperto, quali hai risolto e l'ultimo che hai aperto | `UserDefaults` | No |
| Registro della richiesta di valutazione — le date in cui GeoSweeper ha chiesto a iOS di mostrare la scheda di valutazione nativa, e quale traguardo ha attivato l'ultima | `UserDefaults` | No |
| Registro del controllo aggiornamenti — quando GeoSweeper ha controllato l'App Store l'ultima volta, il numero di versione più recente che vi ha trovato, e quale avviso di aggiornamento hai già visto o nascosto | `UserDefaults` | No |
| Contatori della prova gratuita — quanti dei tuoi 5 paesi gratuiti della mappa e delle tue 5 partite gratuite di Classic hai usato | `UserDefaults` | No |
| Record per paese — vittorie, sconfitte, miglior tempo e data di sblocco, per ogni paese a cui hai giocato, conservato separatamente per ciascuna mappa | Due file JSON nella cartella Application Support dell'app: `progress.json` per Expert e `progress-normal.json` per Normal | No |
| Cronologia della modalità Classic — dimensione del tabellone, difficoltà, numero di mine, tempo e vittoria o sconfitta di ogni partita di Classic terminata | Un file JSON (`Classic/history.json`) nella cartella Application Support dell'app | No |
| Progressi di Infinite Tower — la riga che hai raggiunto, la vista salvata e le righe che hai completato, conservati separatamente per ciascuna torre | Due database SQLite locali: `Tower/world.sqlite` per Expert e `Tower/world-normal.sqlite` per Normal | No |
| Promemoria che hai autorizzato — le due notifiche programmate descritte più avanti | Il pianificatore di notifiche di iOS stesso, sul tuo dispositivo | No |

Niente di tutto questo viene trasmesso, venduto o condiviso con nessuno, noi compresi. Il
traffico di StoreKit, il controllo degli aggiornamenti e i link esterni che tocchi (tutti
descritti più avanti) non ne trasportano nulla. Un backup del dispositivo iOS può includere
questi file come parte del backup dell'app nel suo insieme: quel backup viene avviato da te
o da iOS, mai da GeoSweeper, e resta dove lo invii (iCloud o il tuo computer), non presso
di noi.

## Nessun account, nessun accesso, nessun cloud

GeoSweeper non chiede mai nome, indirizzo email, numero di telefono, data di nascita o
qualsiasi altra informazione identificativa: non c'è nulla con cui accedere, perché non
esiste un account. I tuoi progressi non vengono sincronizzati tramite iCloud, CloudKit o
qualsiasi altro servizio: risiedono solo sul dispositivo su cui stai giocando. Gioca lo
stesso paese su un secondo dispositivo e lì ricomincerà da zero, perché non esiste da
nessuna parte una copia su server da cui sincronizzare.

## Ciò che deliberatamente non viene salvato

Il tabellone su cui stai giocando — ogni casella che hai aperto, ogni bandierina che hai
piazzato — viene conservato solo in memoria mentre giochi. Questo vale sulla mappa
(Normal o Expert), nella modalità Classic e in Reverse Minesweeper, dove le mine che hai
piazzato su un puzzle non risolto non vengono salvate. Chiudi l'app a metà partita e quel
tabellone sparisce; non viene mai scritto su disco, e non esiste un salvataggio automatico
da cui riprendere un tabellone non finito. Solo una partita *terminata* (una vittoria o una
sconfitta) aggiorna il record per paese o la cronologia di Classic, e solo un puzzle
risolto segna un puzzle di Reverse Minesweeper come risolto. Infinite Tower è l'unica
eccezione, per scelta progettuale: la riga su cui ti trovi viene salvata dopo ogni mossa,
come descritto sopra.

## L'unica cosa che sembra non essere locale

La prima volta che avvii l'app, la mappa si apre vicino al tuo paese: proprio su di esso,
oppure su un piccolo paese vicino, così che il primo tabellone sia breve. Ciò deriva
dall'**impostazione della regione** del tuo dispositivo (il paese legato alla tua lingua e
alle tue impostazioni locali, lo stesso che iOS usa per scegliere una tastiera e un
calendario), non dal GPS, dal Wi-Fi o da qualsiasi altra forma di rilevamento della
posizione. GeoSweeper non richiede l'accesso alla posizione e non potrebbe leggere le tue
coordinate nemmeno se volesse.

## Promemoria

Nella schermata di benvenuto, la prima volta che apri GeoSweeper, iOS ti chiede se l'app
può inviarti notifiche. È l'unica volta in cui GeoSweeper lo chiede, e puoi rispondere di
no; l'app funziona esattamente allo stesso modo in entrambi i casi. Se le autorizzi,
GeoSweeper programma al massimo due promemoria: uno tre giorni dopo l'ultima volta che hai
aperto l'app e uno sette giorni dopo, ciascuno recapitato alle 19:00 ora locale. Ogni volta
che apri l'app entrambi vengono posticipati, quindi chi continua a giocare non vede mai
nessuno dei due, e dopo il secondo non ce ne sono altri.

I promemoria sono notifiche locali: vengono programmati sul tuo dispositivo da iOS stesso,
non inviati da un server, e GeoSweeper non ha alcun servizio di notifiche push, nessun
token del dispositivo e nessun modo di inviarti qualcosa dall'esterno dell'app. Il loro
testo è fisso — un breve invito a tornare alla mappa — e non contiene dati sui progressi né
nulla di promozionale. Puoi disattivarli in qualsiasi momento in
**Settings → Notifications → GeoSweeper** sul tuo dispositivo; l'app non te lo chiederà
più.

## Controllo degli aggiornamenti

Al massimo una volta al giorno, quando apri GeoSweeper, l'app chiede al servizio pubblico
di ricerca dell'App Store di Apple (`itunes.apple.com/lookup`) quale versione di GeoSweeper
è attualmente sull'App Store. La richiesta contiene solo l'ID App Store di GeoSweeper, che
è lo stesso per tutti — nessun account, nessun identificativo del dispositivo, nessun
progresso e niente su come giochi. La risposta è un numero di versione. Se è più recente di
quella che stai usando, compare un pallino sul pulsante Settings e un avviso in Settings
offre un link alla pagina dell'app sull'App Store. Il numero di versione viene conservato
sul tuo dispositivo, così l'avviso può sparire da solo una volta che hai aggiornato.

Come per qualsiasi richiesta su internet, il server di Apple vede l'indirizzo IP del tuo
dispositivo quando risponde. Questo dato è trattato da Apple ai sensi
dell'[Informativa sulla privacy di Apple](https://www.apple.com/legal/privacy/), non da noi:
GeoSweeper non riceve mai il tuo indirizzo IP, e non abbiamo alcun server che la richiesta
possa raggiungere. Se il controllo non riesce, per esempio perché sei offline, non succede
nulla e l'app riprova più tardi.

## Autorizzazioni

L'unica autorizzazione che GeoSweeper chiede è quella di inviare notifiche, per i due
promemoria descritti sopra. Non chiede mai l'accesso a fotocamera, libreria foto,
microfono, posizione, contatti, calendario, dati sanitari o dati di movimento. Questo
corrisponde al file `Info.plist` dell'app: non contiene una sola voce di descrizione
d'uso, perché l'autorizzazione alle notifiche non ne richiede.

## Acquisti

GeoSweeper si scarica gratuitamente, e ciascuna delle sue quattro modalità ha la propria
prova gratuita. I tuoi primi 5 paesi — su una qualsiasi delle due mappe, di qualsiasi
livello, Beginner compreso — sono gratuiti, e una volta giocato un paese, questo resta
rigiocabile per sempre, su entrambe le mappe, anche dopo che la prova è esaurita. La
modalità Classic ti offre 5 partite gratuite allo stesso modo. Infinite Tower è gratuita
fino alla riga 5, sia sulla torre Normal sia sulla torre Expert. Reverse Minesweeper ti
permette di aprire gratuitamente 2 puzzle diversi, e ogni puzzle che hai aperto resta
rigiocabile per sempre. Oltre questi limiti ci sono quattro acquisti indipendenti e un
pacchetto, tutti una tantum, non consumabili, offerti tramite StoreKit di Apple ed
elaborati interamente da Apple:

- **All Countries** — sblocca in modo permanente tutti i 204 paesi sia sulla mappa Normal
  sia sulla mappa Expert.
- **Classic Lifetime** — sblocca in modo permanente le partite illimitate di Classic una
  volta esaurite le tue 5 gratuite.
- **Infinite Tower Lifetime** — sblocca in modo permanente la salita oltre la riga 5 su
  entrambe le torri.
- **Unlock Reverse** — sblocca in modo permanente un puzzle di Reverse Minesweeper per ogni
  paese.
- **Unlock Everything** — un unico acquisto che concede in una volta tutti e quattro quelli
  sopra. Viene offerto solo finché non possiedi nessuno dei quattro.

Nessuno di questi si rinnova, e GeoSweeper non offre abbonamenti di alcun tipo.

È Apple, non GeoSweeper, a elaborare ogni pagamento. Nessun numero di carta, indirizzo di
fatturazione o credenziale dell'Apple Account ci è mai visibile: StoreKit comunica all'app
solo ciò che le serve per mostrare una schermata di acquisto e concedere l'accesso, cioè il
prezzo da mostrare e se possiedi attualmente ciascun articolo. Queste risposte restano sul
tuo dispositivo; GeoSweeper non gestisce un proprio server per gli acquisti e non ha alcun
posto dove inviarle. Il ripristino degli acquisti chiede ad Apple di riconfermare ciò che
possiede il tuo Apple Account e applica la risposta in locale: non crea né trasmette alcun
nuovo record.

Vedi anche [App Store & Privacy](https://www.apple.com/legal/privacy/data/en/appstore/),
[Media Services Terms](https://www.apple.com/legal/internet-services/itunes/) e
[Standard EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/) di
Apple, che regolano l'acquisto stesso.

## Comunicazioni con l'assistenza

Se scrivi a ivnsjdev@gmail.com, riceviamo il tuo indirizzo email, ciò che scrivi e
qualsiasi allegato che scegli di aggiungere. Li usiamo solo per risponderti e per risolvere
il problema per cui ci hai scritto: la nostra base giuridica è il nostro legittimo
interesse a rispondere alle persone che ci contattano. Quella casella di posta è un normale
account Gmail, trattato da Google LLC ai sensi delle
[Norme sulla privacy di Google](https://policies.google.com/privacy), e ospitato su
un'infrastruttura che potrebbe trovarsi al di fuori del tuo paese, motivo per cui tale
trasferimento viene indicato qui. Conserviamo le email di assistenza per un massimo di 24
mesi e poi le eliminiamo; puoi chiederci in qualsiasi momento di eliminare prima una
specifica email scrivendo allo stesso indirizzo.

## Link esterni

Le schermate di acquisto di GeoSweeper rimandano all'informativa sulla privacy di questo
sito e allo Standard EULA di Apple. Settings può rimandare alla pagina dell'App Store per
scrivere una recensione e, quando è disponibile un aggiornamento, alla pagina di
GeoSweeper sull'App Store. A nessuno di questi link vengono aggiunti dati dell'utente o
identificativi specifici dell'app: sono semplici URL, uguali per tutti.

## Niente da scommettere

GeoSweeper non ha valuta interna, bottini, estrazioni a premi né alcuna funzione in cui un
risultato venga messo in palio o scommesso. Ogni acquisto ha un prezzo fisso e dichiarato
per l'accesso permanente a dei contenuti; nulla può essere vinto, perso o giocato
d'azzardo.

## Cosa NON facciamo

- Nessuna analisi, segnalazione di arresti anomali o telemetria di alcun tipo
- Nessuna pubblicità, nessuna rete pubblicitaria e nessun identificativo pubblicitario
- Nessun tracciamento tra app o tra siti, e nessun intermediario di dati
- Nessun account, nessun accesso, nessuna password
- Nessun server di notifiche push — i due promemoria sono programmati sul tuo dispositivo
- Nessun accesso a fotocamera, libreria foto, microfono, contatti, posizione precisa o
  approssimativa, né dati sanitari
- Nessun addestramento di modelli di apprendimento automatico sui tuoi dati
- Nessun SDK di terze parti di alcun tipo: l'unico codice in questa app è il nostro

Questo corrisponde all'etichetta **Data Not Collected (dati non raccolti)** che GeoSweeper
riporta sull'App Store.

## Conservazione e cancellazione

Eliminare l'app elimina tutti i file che ha memorizzato sul tuo dispositivo —
impostazioni, record per paese su entrambe le mappe, cronologia di Classic, progressi di
Reverse Minesweeper ed entrambe le salite di Infinite Tower — e annulla qualsiasi
promemoria ancora programmato, immediatamente e completamente, perché non è mai esistita
una copia su server da conservare o da eliminare da parte nostra. Un backup iCloud del
dispositivo effettuato prima dell'eliminazione può contenerne ancora una copia; quel backup
è interamente sotto il tuo controllo tramite
**Settings → your name → iCloud → Manage Account Storage** sul tuo dispositivo. Le email
di assistenza vengono conservate ed eliminate separatamente, come descritto sopra.

## I tuoi diritti

Poiché GeoSweeper non conserva alcuna copia dei tuoi dati dell'app, i diritti di accesso,
rettifica, esportazione e cancellazione descritti dal GDPR, dal GDPR del Regno Unito e dal
CCPA/CPRA sono diritti che eserciti già direttamente, sul tuo dispositivo: qui non esiste
alcun record che possiamo produrre o cancellare per tuo conto. L'unico posto in cui
conserviamo qualcosa è un'email di assistenza che ci hai inviato, e puoi chiedere di
visualizzarla, correggerla o eliminarla in qualsiasi momento scrivendo a
ivnsjdev@gmail.com. Non vendiamo né condividiamo informazioni personali per la pubblicità
comportamentale intercontestuale, e non lo abbiamo mai fatto. Se ritieni che abbiamo
gestito in modo improprio i tuoi dati, hai il diritto di presentare un reclamo alla tua
autorità locale per la protezione dei dati.

## Bambini

GeoSweeper ha una classificazione per età adatta a un pubblico generale e non è rivolto
specificamente ai bambini. Non raccogliamo consapevolmente informazioni personali da
nessuno, compresi i bambini sotto i 13 anni, e nell'app non c'è nulla che potrebbe farlo:
nessuna chat, nessuna condivisione, nessuna funzione social, nessuna pubblicità e nessun
account tramite cui terze parti possano raggiungere un bambino.

## Modifiche a questa informativa

Se questa informativa cambia, la data in alto cambierà di conseguenza, e una modifica
sostanziale a ciò che GeoSweeper fa con i dati verrà segnalata anche nelle note di
rilascio di quell'aggiornamento.

L'aggiornamento del 7 dicembre 2026 aggiunge i due promemoria facoltativi e il controllo
giornaliero degli aggiornamenti, e copre Reverse Minesweeper, le torri Normal ed Expert e
il pacchetto Unlock Everything.

## Contatto

ivnsjdev@gmail.com
