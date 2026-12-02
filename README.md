# Riordina Spotify: come iniziare

L'app è una pagina web. Si apre da questo indirizzo:
**https://perullifederico-dotcom.github.io/riordina-spotify/**

I codici che inserisci restano solo nel browser che stai usando. Non vanno mai incollati in chat.

Prima di usarla la prima volta, servono due codici gratuiti. Si creano una volta sola.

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
8. Sotto la scritta **Client ID** c'è una lunga sequenza di lettere e numeri. Selezionala e copiala (tasto destro → Copia). Tienila da parte: ti serve nella Parte 3.
   - Vedrai anche **View client secret**: **non** cliccarlo, non serve.

## Parte 2: il codice di Last.fm (API key)

Spotify non dice più alle app nuove il genere e l'umore dei brani. Per capirli l'app usa Last.fm, un sito dove gli utenti descrivono canzoni e artisti con delle etichette.

1. Apri questo link: https://www.last.fm/join
2. Compila **Username**, **Email**, **Password**, metti la spunta sulle condizioni e premi **Create my account**. (Se hai già un account Last.fm, salta ai punti successivi e accedi.)
3. Apri la tua posta, trova il messaggio di Last.fm e clicca sul link per confermare l'account.
4. Apri questo link: https://www.last.fm/api/account/create
5. Compila:
   - **Contact email**: la tua email
   - **Application name**: scrivi `Riordina Spotify`
   - **Application description**: scrivi `Uso personale`
   - **Callback URL** e **Application homepage**: lascia vuoti
6. Premi **Submit**.
7. Nella pagina successiva, accanto a **API key** c'è una sequenza di lettere e numeri. Copiala. (**Shared secret** non serve.)

## Parte 3: usare l'app

1. Apri https://perullifederico-dotcom.github.io/riordina-spotify/
2. Nella casella **Client ID dell'app Spotify** incolla il codice della Parte 1.
3. Nella casella **API key di Last.fm** incolla il codice della Parte 2.
4. Premi **Salva**.
5. Premi il pulsante verde **Accedi con Spotify**. Si apre una pagina di Spotify: premi **Accetto** (o **Agree**). Torni automaticamente all'app, e in alto vedrai "Collegata come …".
6. Nella sezione 3 premi **Analizza**. Vedrai una barra che si riempie. La prima volta, se hai molti brani, può volerci qualche minuto: lascia la pagina aperta. Le volte successive è molto più veloce.
7. Alla fine compare la sezione **4. Playlist proposte**. Premi le schede **Genere**, **Lingua**, **Umore**, **Occasione** per vedere i diversi raggruppamenti. Premi **Vedi i brani** per controllare cosa c'è dentro.
8. Togli la spunta alle playlist che non vuoi. Puoi anche cambiare il nome scrivendo nella casella.
9. Quando sei soddisfatta, premi **Crea le playlist selezionate**, leggi il riepilogo e premi **Sì, creale**. Le playlist saranno **private** e avranno "[Riordino]" davanti al nome. Le tue playlist di prima non vengono toccate.

Vuoi solo vedere com'è fatta, senza codici? Premi **Prova con dati di esempio**.

## Se qualcosa non va

- **"INVALID_CLIENT: Invalid redirect URI"** dopo aver premuto "Accedi": l'indirizzo scritto al punto 5 della Parte 1 non è identico. Torna su https://developer.spotify.com/dashboard, apri la tua app, premi **Settings**, poi **Edit**, e correggilo.
- **"La API key di Last.fm non è valida"**: ricopia la API key della Parte 2 e premi Salva.
- Usi un altro computer o un altro browser? Dovrai incollare di nuovo i due codici.

## Limiti da sapere

- Spotify lascia leggere solo i brani delle playlist create da te, non di quelle che segui.
- Per gli artisti poco conosciuti Last.fm spesso non ha etichette: quei brani finiscono tra i "non classificati".
- La lingua "Inglese" è un'ipotesi: la uso quando non trovo altri indizi.
