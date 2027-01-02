# Privacy di KinoBox

## In breve

KinoBox funziona senza account. Non contiene pubblicità, non traccia chi la usa e nessun dato viene venduto. Conta solo quanti dispositivi sono attivi, in forma anonima, e puoi spegnere anche questo. Il sito di KinoBox non usa cookie.

## Chi risponde dei dati

KinoBox è curata da Manuel Bellotti. Per qualsiasi richiesta scrivi a kinobox01@gmail.com.

## Cosa resta sul dispositivo

Liste, credenziali del fornitore, profili, preferiti e punti di visione sono salvati nell'app. Senza account non arrivano a noi.

La fotocamera si usa solo se scegli di inquadrare il codice di una TV. Le immagini restano sul dispositivo e non vengono salvate.

I film e gli episodi che scarichi, presi direttamente dal fornitore della tua lista, restano nello spazio privato dell'app: non si sincronizzano e spariscono se la disinstalli.

Se detti una ricerca, la voce va al servizio vocale del tuo dispositivo, di solito quello di Google. KinoBox riceve solo il testo.

## Se crei un account

Serve per la sincronizzazione e, se vuoi, per mandarci richieste. Usiamo Firebase, di Google, che conserva:

- email e password di accesso, la password in forma protetta;
- dati tecnici di accesso, come indirizzo IP e tipo di dispositivo, per sicurezza;
- liste, credenziali, profili, preferiti, punti di visione e minuti guardati per gli obiettivi, cifrati sul tuo dispositivo prima dell'invio. Noi non possiamo leggerli;
- un segnaposto vuoto per contare gli account, eliminato insieme all'account.

Per collegare una TV con un codice, KinoBox crea su Firebase un account temporaneo con un indirizzo casuale. Serve a passare alla TV l'accesso, cifrato, e viene eliminato a collegamento fatto o a codice scaduto. Se la TV si spegne prima, viene eliminato quando riapri KinoBox.

L'accesso è gestito da Google negli [Stati Uniti](https://firebase.google.com/support/privacy).

## Conteggio dei dispositivi attivi

Per sapere quanto è usata, KinoBox aggiunge uno a un contatore su Firebase al massimo una volta al giorno e una al mese. I contatori dicono solo quanti dispositivi sono attivi, quanti sono nuovi e quanti sono TV.

Non partono identificativi, account, liste o titoli. Google, che ospita i contatori, vede l'indirizzo IP della connessione. I totali non riguardano persone singole e si conservano senza scadenza. Per spegnere il conteggio apri **Opzioni**, poi **Informazioni**.

## Richieste e segnalazioni

Se hai un account puoi mandarci una richiesta o segnalare un problema. Riceviamo il testo, le foto che alleghi, la tua email, il codice dell'account, la versione dell'app, il sistema del dispositivo (su Android anche versione e modello), la lingua e la data.

A differenza dei dati sincronizzati, le richieste non sono cifrate sul dispositivo: le leggono solo chi le ha scritte e chi cura KinoBox. Restano su Firebase finché tu o noi le eliminiamo, e si cancellano insieme all'account.

Per limitare gli invii ripetuti, Firebase tiene anche il codice dell'account con ora e numero degli ultimi invii. Se elimini l'account entro un giorno dall'ultima richiesta, questa nota può restare, senza email né testo. Per farla togliere scrivici.

Se ci mandi un video per email, lo riceviamo nella nostra casella di posta.

## Servizi contattati dall'app

Come ogni sito, questi servizi vedono il tuo indirizzo IP:

- il fornitore della tua lista, la guida TV e i siti dei loghi che questi indicano;
- TMDB, per tendenze, trame, attori e foto: riceve i titoli e i nomi cercati;
- Wikidata, Wikimedia Commons e TVmaze, quando TMDB non risponde o non conosce il titolo;
- YouTube, di Google, solo se tocchi Trailer: il video arriva da lì, anche quando si guarda dentro KinoBox, e valgono le [regole di Google](https://policies.google.com/privacy?hl=it);
- GitHub, che ospita il sito, i download e il controllo degli aggiornamenti.

Su Android KinoBox contatta il fornitore della tua lista anche quando è chiusa, per aggiornare la lista con la frequenza scelta nella sezione Liste. Su telefoni e tablet cerca anche le nuove puntate delle serie preferite: con le liste Xtream ogni 2 ore circa, oppure ogni 12 per le serie ferme da più di un mese. Su computer le cerca finché è aperta, anche ridotta a icona.

Il controllo avviene sul dispositivo: gli avvisi non passano da noi e si spengono in **Opzioni**, poi **Notifiche**. Se lo consenti, Android non applica a KinoBox il risparmio energetico, così i controlli restano in orario.

## Per quanto tempo, e i tuoi diritti

I dati dell'account restano finché lo elimini, dall'app con **Elimina l'account** o scrivendoci. Google completa la rimozione dalle proprie copie entro 180 giorni. Puoi chiedere accesso, correzione, copia o cancellazione, e rivolgerti al [Garante per la protezione dei dati personali](https://www.garanteprivacy.it).
