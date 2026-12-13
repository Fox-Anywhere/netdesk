# netdesk

Strumenti di rete per Windows in un solo programma: monitor continuo di più host con avvisi DOWN/UP e report,
traceroute, gestione del file hosts con copia di sicurezza, e controlli veloci su DNS, certificati TLS, MTU, subnet e
interfacce. Lavora sul tuo PC e contatta solo gli host che indichi tu.

> **English:** a Windows network toolbox in one program — multi-host ping/TCP monitor with DOWN/UP alerts and HTML/CSV
> reports, traceroute, hosts-file manager with backups, and quick DNS, TLS certificate, MTU, subnet and interface checks.
> Runs locally and only contacts the hosts you choose. The interface and docs are in Italian.

**Download:** pagina [Releases](https://github.com/Fox-Anywhere/netdesk/releases). Windows a 64 bit, nessuna
installazione: estrai lo zip e avvia `netdesk.exe`.

Questo repository distribuisce il programma: il codice sorgente non è pubblicato. I file non hanno una firma digitale,
quindi Windows può mostrare un avviso al primo avvio: vedi [Primo avvio](#primo-avvio).

## Perché esiste

netdesk è stato sviluppato con l'intelligenza artificiale, per aiutare chi lavora su reti e sicurezza a fare più in
fretta i controlli di tutti i giorni: seguire degli host durante un cambio o un upgrade, sapere da quando un servizio
non risponde e per quanto è rimasto giù, preparare un report per il cliente o per un ticket al supporto del produttore.

## Cosa fa

- **Monitor:** ping ICMP o controllo di una porta TCP su più host insieme, con orari al millisecondo. Un host passa a
  DOWN dopo 3 risposte mancate e torna UP dopo 2 riuscite (valori modificabili); a ogni cambio compare un avviso nella
  finestra, con la durata del disservizio. Anche le interruzioni più brevi finiscono nel report. Se il problema è del
  tuo PC (rete scollegata, gateway che non risponde) l'evento è segnato «lato operatore». Lo storico si esporta in HTML
  e CSV.
- **Traceroute:** salti con latenza, perdita e nome.
- **File hosts:** aggiungi, modifica, disattiva o elimina voci. Il salvataggio chiede i permessi di amministratore e fa
  prima una copia di sicurezza, che si può ripristinare.
- **Altri strumenti:** confronto delle risposte DNS di più resolver, certificato TLS di un servizio e sua scadenza, MTU
  massima verso un host, calcolo e sovrapposizione di subnet, interfacce del PC e IP pubblico (solo su richiesta).

## Primo avvio

1. Dalla pagina [Releases](https://github.com/Fox-Anywhere/netdesk/releases) scarica
   `netdesk-<versione>-windows-x64.zip`. Non serve «Source code»: lo aggiunge GitHub e contiene solo questa pagina e
   le licenze.
2. Controlla che l'impronta SHA-256 dello zip sia uguale a quella scritta in `SHA256SUMS.txt`:

   ```powershell
   Get-FileHash .\netdesk-0.1.0-windows-x64.zip -Algorithm SHA256
   ```

3. Se coincide, sblocca lo zip prima di estrarlo: tasto destro → **Proprietà** → spunta **Sblocca** → **OK** (oppure
   `Unblock-File .\netdesk-0.1.0-windows-x64.zip` in PowerShell). Così Windows non tratta i file estratti come
   scaricati da internet.
4. Estrai tutta la cartella, non solo `netdesk.exe`: senza la cartella `_internal` il programma non parte.

Se non hai sbloccato lo zip, al primo avvio può comparire **PC protetto da Windows** (Microsoft Defender SmartScreen)
con «Editore sconosciuto». Succede ai programmi senza firma digitale che non sono ancora stati scaricati da molte
persone. Se l'impronta coincide, clicca **Esegui comunque**; se vedi solo «Non eseguire», clicca prima **Ulteriori
informazioni**. Su un PC gestito dall'azienda, o con Smart App Control attivo, Windows può bloccare il programma
senza offrire «Esegui comunque»: in quel caso chiedi a chi gestisce il PC.

## Uso

Doppio clic su `netdesk.exe` per la finestra. Da terminale si usa `netdesk-cli.exe`: senza argomenti apre
un'interfaccia a tutto schermo, con un comando fa una cosa sola.

```
netdesk-cli ping 10.0.0.1 srv-dc01 fw01:443 --html report.html     # monitor fino a Ctrl+C, poi il report
netdesk-cli ping Portale=portale.example.it:443 --interval 0.5     # etichetta=host per dare un nome nel report
netdesk-cli trace 8.8.8.8 --rounds 5                                # traceroute
netdesk-cli dns portale.example.it -r 1.1.1.1 -r 8.8.8.8            # i resolver rispondono uguale?
netdesk-cli tls portale.example.it:8443                             # certificato e scadenza
netdesk-cli port fw01 22 443 8443                                   # porte aperte
netdesk-cli sessions                                                # sessioni salvate
netdesk-cli report 12 --csv report.csv --html report.html           # rifà il report di una sessione
netdesk-cli hosts list                                              # voci del file hosts (sola lettura)
```

Codici di uscita: 0 tutto bene; 1 errore; 2 condizione da segnalare (per esempio un DOWN nella sessione, una porta
chiusa, un certificato in scadenza). La guida completa è nel file `GUIDA.md` dentro lo zip.

## Limiti da conoscere

- È pensato per sessioni di lavoro, con netdesk aperto: non è un sistema di monitoraggio permanente e non manda avvisi
  quando il programma è chiuso.
- I nomi degli host si risolvono una volta, all'avvio della sessione: se l'IP cambia a metà, l'host risulta DOWN fino
  alla sessione successiva.
- Dove un firewall blocca il ping, usa il controllo di una porta TCP (`host:porta`).
- Microsoft Defender può bloccare o annullare una modifica del file hosts che reindirizza domini molto noti: la
  finestra spiega dove consentirla.
- Lo storico resta sul PC (`%LOCALAPPDATA%\netdesk`): i campioni per 30 giorni, gli eventi per sempre.

## Licenza

Uso gratuito, anche per lavoro: vedi [LICENZA.txt](LICENZA.txt). Componenti di terzi in
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). Contatto: contatti@damicodavide.com
