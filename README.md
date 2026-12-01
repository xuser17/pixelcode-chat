# PixelCode Chat — prototipo di messaggistica tramite mosaici

## Come funziona
- Al primo accesso si sceglie uno username. Sullo stesso browser, alle visite successive si riapre la lista delle chat.
- Per iniziare una conversazione si inserisce lo username dell'altra persona.
- Ogni messaggio include nel contenuto cifrato: mittente, destinatario, ID conversazione, ID messaggio, data e testo.
- Il mittente genera un mosaico proprietario. Il destinatario lo inquadra o carica una foto; dopo aver inserito la password condivisa, il messaggio viene aggiunto alla chat corretta.
- Per rispondere, il destinatario genera un nuovo mosaico. La conversazione mantiene lo stesso ID.
- La password può avere anche un solo carattere o essere un simbolo. Non viene inserita nel mosaico e non è conservata su disco dall'app. Rimane in memoria finché la pagina resta aperta.

## Limite importante: niente sincronizzazione automatica
Questa versione è progettata come **chat a scambio QR**, non come messaggistica live: il codice va mostrato all'altra persona e scansionato. Le chat e la cronologia vengono salvate in `localStorage` sul singolo dispositivo. Non vengono sincronizzate tra dispositivi e non esiste un account centrale. Gli username non sono verificati e possono essere imitati.

Per una versione pubblica con account verificati, username univoci, messaggi sincronizzati e consegna online serve un backend HTTPS con autenticazione, database, regole di accesso, gestione abusi e backup. Non caricare questa versione come se offrisse tali funzioni.

## Cifratura e sicurezza
- AES-256-GCM con chiave derivata da password tramite PBKDF2-SHA-256 (310.000 iterazioni), salt casuale e IV casuale per messaggio.
- La password può essere lunga anche un solo carattere, ma questo la rende estremamente facile da indovinare. Per informazioni riservate usa una password robusta e concordala su un canale diverso.
- La cronologia locale è salvata in chiaro nel profilo browser per poterla mostrare alla riapertura. Chi può sbloccare il dispositivo o accedere al profilo browser potrebbe leggerla.
- Questa è una versione prototipale: prima di un rilascio pubblico occorrono revisione indipendente della sicurezza, test su diversi dispositivi e condizioni di luce, accessibilità, privacy policy e procedure di gestione delle segnalazioni.

## Pubblicazione su GitHub Pages
1. Crea un repository GitHub pubblico (con l'aiuto di un adulto, se necessario).
2. Carica nella radice del repository tutti i file di questa cartella.
3. Vai in **Settings → Pages**.
4. Seleziona **Deploy from a branch**, branch `main`, cartella `/ (root)`, quindi **Save**.
5. Dopo la pubblicazione, apri il link HTTPS in Chrome/Android.
6. Concedi accesso alla fotocamera quando richiesto. Per installarla, usa **Aggiungi a schermata Home**.

## File
- `index.html`: applicazione completa
- `manifest.webmanifest`: manifest PWA
- `sw.js`: cache offline della shell
- `icon.svg`, `icon-192.png`, `icon-512.png`: icone
