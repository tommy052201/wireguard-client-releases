# WireGuard TV — Download

Client WireGuard per Fire TV e Android TV. Questo repo contiene solo i file da scaricare: il codice è privato.

## Quale file scaricare

Ogni [release](../../releases/latest) contiene i file aggiornati; i link diretti puntano sempre all'ultima versione.

| Dispositivo | File |
|---|---|
| Fire TV / Android TV | [`wireguard-tv.apk`](https://github.com/tommy052201/wireguard-client-releases/releases/latest/download/wireguard-tv.apk) |
| Fire TV Stick 4K Select (**Vega OS**) | [`wireguard-tv-armv7.vpkg`](https://github.com/tommy052201/wireguard-client-releases/releases/latest/download/wireguard-tv-armv7.vpkg) |
| Altri modelli con Vega OS | `wireguard-tv-aarch64.vpkg`, `wireguard-tv-x86_64.vpkg` |

Se la Fire TV ti fa installare app da Downloader usa l'APK; se non permette APK usa il `.vpkg`.

## Installare su Fire TV / Android TV (APK)

1. Installa **Downloader** dall'Amazon Appstore.
2. Aprilo e inserisci il codice **`9618861`** (scarica sempre l'ultima versione).
3. Conferma. La prima volta Fire OS chiede di consentire *Installa app sconosciute* a Downloader.

Gli aggiornamenti successivi si installano dall'app (pulsante **Aggiorna** o *Impostazioni → Cerca aggiornamenti*).

## Installare su Fire TV con Vega OS (.vpkg)

Vega non usa APK né Downloader: il `.vpkg` si installa dal PC con **[Vega Sideloader](https://github.com/tommy052201/vega-sideloader-releases)** (app Windows, prepara da sola tutto il necessario).

1. Sulla TV: *Impostazioni → La mia Fire TV → Opzioni sviluppatore* → **Developer Mode** acceso e **Connection Mode = TCP/IP**.
2. Sul PC installa Vega Sideloader dalla sua pagina e aprilo.
3. Scegli la tua Fire TV, incolla il link del `.vpkg` qui sopra (oppure scegli il file scaricato) e premi **Installa**.
4. Al primo avvio la TV chiede il consenso *aggiungere VPN*: accettalo.

Per aggiornare ripeti il passo 3 con il `.vpkg` nuovo: i tunnel salvati restano. Su Vega l'app non si aggiorna da sola e mancano alcune funzioni che il sistema non permette (avvio automatico all'accensione, esclusione di app dalla VPN, controllo da ADB).
