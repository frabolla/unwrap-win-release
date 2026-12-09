# Unwrap per Windows

**Apri con un doppio clic i file firmati digitalmente `.p7m` e `.m7m` e vedi subito il documento contenuto** — PDF, fattura elettronica impaginata, XML, JSON, testo o immagine — senza dover installare programmi di firma. La verifica della firma c'è, ma solo quando la chiedi.

Questa è la versione per **Windows 11** di Unwrap, l'app che esiste anche per macOS. Gratuita, senza pubblicità, senza statistiche.

> ## ⚠️ Versione beta
> Unwrap per Windows è in **beta**: l'app è stata provata su poche macchine. La 0.1.4 corregge gli aggiornamenti, la 0.1.5 aggiunge la versione nativa ARM64 e la 0.1.6 le fatture europee e altre funzioni della versione per Mac; la 0.1.7 corregge i difetti trovati nella revisione del codice; la 0.1.8 legge i file in un processo separato e aggiunge Condividi, il blocco con Windows Hello, lo schermo intero e il doppio tocco. I test automatici passano su Windows x64 e ARM64; le funzioni desktop, e in particolare quelle delle ultime versioni, richiedono ancora prove manuali. Può avere difetti. Se trovi un problema, apri una segnalazione nella sezione **Issues** di questa pagina: dì cosa stavi facendo e, se puoi, la versione che trovi in *Impostazioni ▸ Informazioni*. **Non allegare documenti veri.**

## Scaricare e installare

1. Vai su **[Releases](../../releases/latest)** e scarica `Unwrap-…-win-x64-Setup.exe`
   per Intel/AMD oppure `Unwrap-…-win-arm64-Setup.exe` per un PC ARM64.
2. Avvialo e segui la procedura (serve la conferma dell'amministratore). Dopo l'installazione il doppio clic su un `.p7m` o `.m7m` apre Unwrap.

**Se hai la 0.1.2 o la 0.1.3:** l'avvio dell'aggiornamento automatico ha un difetto
che può chiudere l'app senza installare la nuova versione. Per ricevere la
correzione, chiudi Unwrap e installa manualmente la **0.1.4 o successiva** dagli
allegati della release. Non serve disinstallare e le impostazioni restano.
La versione corretta mostra barra e percentuale durante il download, chiede
l'autorizzazione di Windows e resta aperta se annulli o l'installer non parte.

**Se hai già la 0.1.0 o la 0.1.1:** dalla **0.1.2** è cambiata la chiave che
autentica gli aggiornamenti. Devi installare manualmente la nuova versione:
chiudi Unwrap, scarica l'installer da questa pagina ed eseguilo. Non serve
disinstallare prima; le impostazioni restano. Le vecchie versioni non possono
accettare il nuovo aggiornamento automatico e la nuova app non accetta più la vecchia chiave.

Requisiti: **Windows 11**, processore x64 o ARM64. Le prove manuali sui PC ARM64
restano da completare.

Dalla **0.1.5** anche `Unwrap-…-win-arm64-Setup.exe` permette di scegliere
la versione nativa per i PC ARM64 (per esempio quelli con processore Snapdragon).
Per Intel e AMD usa **x64**. Gli aggiornamenti successivi mantengono l'architettura
installata; per passare da x64 in emulazione ad ARM64 installa manualmente il relativo
pacchetto. La **0.1.4**, pubblicata prima del supporto ARM64, corregge il sistema
di aggiornamento e può essere installata per provare l’aggiornamento alla 0.1.5.

**L'installer non è firmato** con un certificato a pagamento (per ora). Alla prima apertura Windows può mostrare *«Windows ha protetto il PC»*: scegli **Ulteriori informazioni ▸ Esegui comunque**. Per controllare di aver scaricato il file giusto, nelle note di ogni release trovi la sua impronta SHA-256.

## Cosa fa

- Apre `.p7m` (DER, Base64, PEM), buste annidate, firme *detached*, `.m7m` e allegati di PEC `.eml`; riconosce il tipo di documento dai byte, non dall'estensione.
- Mostra PDF, fatture elettroniche impaginate su fogli A4, XML e JSON rientrati e colorati, testo con ricerca, immagini.
- Pannello laterale con cliente, fornitore, numero e IBAN delle fatture italiane,
  poi dati del contenuto, del file e dei firmatari, in sezioni richiudibili.
- **Verifica firma** su richiesta: integrità, catena dei certificati, revoca, marche temporali, con le liste di fiducia eIDAS italiana ed europea.
- Schede o finestre separate (la barra delle schede compare solo con più documenti),
  esportazione PDF, stampa Windows e miniature dei PDF e delle fatture.
- Estrazione in blocco di file e cartelle, con interruzione e PDF facoltativo delle fatture italiane; le firme detached vanno aperte singolarmente.
- Trascinamento del documento estratto verso altre app e scelta del colore dell'icona e del bordo della finestra.
- Italiano e inglese, tema chiaro e scuro.

## Privacy

Aprire e leggere i file è **100% locale**: il contenuto resta in memoria e non viene mai inviato a nessuno. Salvataggio, esportazione ed estrazione in blocco scrivono i file nella destinazione scelta; «Apri con», «Mostra nella cartella» e trascinamento verso altre app creano copie temporanee locali. L'app fa richieste di rete **solo** in questi casi:

1. scaricare **una volta** il foglio di stile della fattura, dopo il tuo permesso;
2. **Verifica firma**, solo quando premi il pulsante (si contattano i servizi di revoca dei certificati e le liste di fiducia; il documento non viene mai inviato);
3. **cercare aggiornamenti**: legge un piccolo file di questa pagina, con la frequenza che scegli nelle Impostazioni (di serie una volta al mese, oppure «Mai»). Non invia né documenti né informazioni sul tuo computer (come per qualunque sito, GitHub vede il tuo indirizzo IP), e scarica e installa solo se confermi. L'aggiornamento è firmato e l'app rifiuta quello con firma non valida;
4. aprire il browser su un link (donazione, assistenza), solo se ci clicchi.

La ricerca degli aggiornamenti parte automaticamente con la frequenza scelta;
con «Mai» resta spenta finché non premi «Cerca ora».

Nessun tracciamento, nessuna pubblicità, nessuna libreria di terzi che raccoglie dati.

## Limite importante

Unwrap **non è un validatore con pieno valore legale**: non copre tutti gli aspetti di una validazione a lungo termine. La verifica della firma è un aiuto per capire cosa c'è in un file, non un parere legale.

## Il codice sorgente

Questa pagina serve solo a distribuire l'app: **contiene gli installer e gli aggiornamenti, non il codice**. Il repository di sviluppo (`unwrap-win`) è **privato**. Tutti i diritti riservati © Francesco Tarini; non c'è una licenza open source.
