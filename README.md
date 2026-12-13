# Vela WG 1.1.0 · Windows x64

## [Scarica Vela WG 1.1.0 per Windows x64](https://github.com/daviidevvvv/vela-wg-updates/releases/download/standalone-16/Vela-WG-Setup-x64.exe)

**Novità** · In **Impostazioni → Avvio con Windows** scegli se avviare Vela accanto all’orologio quando accedi. La funzione è disattivata finché non la abiliti. La VPN non si connette da sola.

**Se hai già Vela WG** disconnetti la VPN quando puoi e scegli **Impostazioni → Controlla adesso**. Le versioni precedenti mostrano “Build 16” per questo aggiornamento. Premi **Installa e chiudi Vela**, conferma la richiesta di Windows e riapri Vela WG. In Impostazioni vedrai **1.1.0**.

**Per la prima installazione o l’aggiornamento manuale** usa solo il link in alto. Se Vela è già aperta, disconnetti la VPN ed esci anche dalla tray prima di avviare il setup. Supporta le build standalone 13, 14 e 15. Chi ha aggiornato da Pilot12 alla 13 deve usare il setup manuale.

<details>
<summary>Verifica del pacchetto</summary>

Il setup include il motore VPN. Gli altri nomi degli eseguibili sono riservati al client di aggiornamento e contengono lo stesso file. I manifest sono firmati con Ed25519. Windows può mostrare “Autore sconosciuto” perché l’eseguibile non ha una firma Authenticode.

SHA-256 di Vela-WG-Setup-x64.exe

`0eebba2c617a330999d5e108529661ef2d8b58e881ece3b449e4ac00ebb35224`

Verificati riconoscimento delle installazioni e rifiuto dei file alterati. L’installazione con privilegi amministrativi e l’avvio al successivo accesso non sono stati provati per questa versione.
</details>

[Storico delle versioni](https://github.com/daviidevvvv/vela-wg-updates/releases) · Il vecchio channel.json riguarda la versione portatile. Progetto indipendente da NordVPN e WireGuard. Le licenze dei componenti accompagnano le release.
