# Riordina Spotify: come iniziare

L'app è una pagina web. Si apre da questo indirizzo:
**https://perullifederico-dotcom.github.io/riordina-spotify/**

Il codice che inserisci resta solo nel browser che stai usando. Non vanno mai incollati in chat.

Prima di usarla la prima volta serve un codice gratuito di Spotify. Si crea una volta sola. Genere, lingua e umore li ricavo da MusicBrainz, un archivio musicale gratuito che non richiede codici.

---

## Parte 1: il codice di Spotify (Client ID)

Serve un account Spotify **Premium**: Spotify lo richiede a chi crea questo tipo di collegamento.

1. Apri questo link: https://developer.spotify.com/dashboard
2. Premi **Log in** e accedi con il tuo solito account Spotify (email e password di Spotify).
3. Se compare una pagina con delle condizioni da accettare, metti la spunta e premi **Accept the terms**. Se ti chiede di confermare l'email, apri la tua posta, trova il messaggio di Spotify e clicca sul link al suo interno, poi torna al link del punto 1.
4. Premi il pulsante **Create app** (in alto a destra).
5. Compila la pagina così:
   - **App name**: scrivi `Riordina Spotify`
   - **App description**: scrivi `Uso personale`
   - **Website**: lascia vuoto
   - **Redirect URIs**: scrivi esattamente `https://perullifederico-dotcom.github.io/riordina-spotify/` (attenzione alla barra `/` finale), poi premi **Add** accanto alla casella
   - **Which API/SDKs are you planning to use?**: metti la spunta su **Web API**
   - In fondo metti la spunta su **I understand and agree…**
6. Premi **Save**.
7. Si apre la pagina della tua app. Premi **Settings** (in alto a destra).
8. Sotto la scritta **Client ID** c'è una lunga sequenza di lettere e numeri. Selezionala e copiala (tasto destro → Copia). Tienila da parte: ti serve nella Parte 2.
   - Vedrai anche **View client secret**: **non** cliccarlo, non serve.

## Parte 2: usare l'app

1. Apri https://perullifederico-dotcom.github.io/riordina-spotify/
2. Nella casella **Client ID dell'app Spotify** incolla il codice della Parte 1.
3. Premi **Salva**.
4. Premi il pulsante verde **Accedi con Spotify**. Si apre una pagina di Spotify: premi **Accetto** (o **Agree**). Torni automaticamente all'app, e in alto vedrai "Collegata come …".
5. Nella sezione 3 premi **Analizza**. Vedrai una barra che si riempie. La prima volta può volerci un po': circa un secondo per ogni artista diverso (con 300 artisti, 5 minuti): lascia la pagina aperta. Le volte successive è molto più veloce.
6. Alla fine compare la sezione **4. Playlist proposte**. Premi le schede **Genere**, **Lingua**, **Umore**, **Occasione** per vedere i diversi raggruppamenti. Premi **Vedi i brani** per controllare cosa c'è dentro.
7. Togli la spunta alle playlist che non vuoi. Puoi anche cambiare il nome scrivendo nella casella.
8. Quando sei soddisfatta, premi **Crea le playlist selezionate**, leggi il riepilogo e premi **Sì, creale**. Le playlist saranno **private** e avranno "[Riordino]" davanti al nome. Le tue playlist di prima non vengono toccate.

Vuoi solo vedere com'è fatta, senza codice? Premi **Prova con dati di esempio**.

## Se qualcosa non va

- **"INVALID_CLIENT: Invalid redirect URI"** dopo aver premuto "Accedi": l'indirizzo scritto al punto 5 della Parte 1 non è identico. Torna su https://developer.spotify.com/dashboard, apri la tua app, premi **Settings**, poi **Edit**, e correggilo.
- Usi un altro computer o un altro browser? Dovrai incollare di nuovo il Client ID.

## Limiti da sapere

- Spotify lascia leggere solo i brani delle playlist create da te, non di quelle che segui.
- Per gli artisti poco conosciuti MusicBrainz spesso non ha informazioni: quei brani finiscono tra i "non classificati".
- La lingua la ricavo dalle etichette o dal paese dell'artista: un artista francese che canta in inglese finirà tra i "Francese". "Inglese" è un'ipotesi quando non trovo altri indizi.
- L'umore e l'occasione spesso sono dedotti dal genere (lo vedi scritto accanto al brano): sono indicazioni di massima.
