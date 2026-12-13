# Vela WG · Windows x64

Canale ufficiale degli aggiornamenti di **Vela WG** di **daviidevvvv** per profili NordVPN con WireGuard integrato.

[Apri l’ultima release e scegli il download corretto](https://github.com/daviidevvvv/vela-wg-updates/releases/latest)

## Vela WG per Windows 64 bit · Aggiornamento dalla build 13 alla 14

**Hai già Vela WG?** Apri **Impostazioni** e leggi il numero in fondo alla finestra. «Candidata 14» indica che questa versione è già installata.

| Cosa trovi sul PC | Cosa fare |
| --- | --- |
| Build 13 installata da zero | [Scarica l’aggiornamento per la 13 installata da zero](https://github.com/daviidevvvv/vela-wg-updates/releases/download/standalone-14/vela-upgrade-x64-a4db69d3145c7fe0f9a7c67d122c390ffc2815d4e66ad1632b89e1fc094aed16.exe) |
| Build 13 aggiornata da Pilot12 | Disconnetti la VPN e scegli **Impostazioni → Controlla adesso**. [Download manuale per la 13 da Pilot12](https://github.com/daviidevvvv/vela-wg-updates/releases/download/standalone-14/vela-upgrade-x64.exe) |
| Build 14 o successiva | Usa **Impostazioni → Controlla adesso**. Vela sceglie la variante compatibile. |
| Nessuna installazione o versione portatile | Questa release aggiorna solo la build 13 standalone. Non contiene un installer completo. |

**Per aggiornare manualmente** disconnetti la VPN, scegli **Esci da Vela** dall’icona accanto all’orologio e avvia solo il file indicato per il tuo PC. Conferma la richiesta di Windows. Riapri Vela e verifica che in Impostazioni compaia 14.

**VelaVPN-Setup-x64.exe non è un file di questo progetto.** Il canale ufficiale è [daviidevvvv/vela-wg-updates](https://github.com/daviidevvvv/vela-wg-updates). Non serve scaricare file JSON o cercare chiavi di firma.

<details>
<summary>Non ricordi come hai installato la 13? Verifica la versione con PowerShell</summary>

Apri PowerShell e incolla questo comando di sola lettura.

```powershell
switch ((Get-FileHash "$env:ProgramFiles\VelaVPN\App\vela-wg.exe").Hash) {
  'd4c59dbad7c2fd34c05d465bd78fedf444d94e034cc36c0e4fb91653bff7a853' { 'Build 13 installata da zero' }
  'ce77a252fd4bab42a5fb643d7c70b1066f5fb210a239f34ca5ca0d5fa12866e4' { 'Build 13 aggiornata da Pilot12' }
  default { 'Non corrisponde alla build 13. Non eseguire questi pacchetti.' }
}
```

</details>

<details>
<summary>Firma e verifiche</summary>

Vela verifica i manifest Ed25519. Gli eseguibili non hanno una firma Windows Authenticode. Per il download manuale confronta il codice SHA-256 con [SHA256SUMS.txt](https://github.com/daviidevvvv/vela-wg-updates/releases/download/standalone-14/SHA256SUMS.txt). La build 14 aggiorna app e tray e mantiene il motore esistente. Il passaggio completo su un PC reale non è stato verificato.

</details>

## Versione portatile precedente

Il vecchio ZIP e `channel.json` riguardano solo la versione portatile con WireGuard esterno. Non usarli per aggiornare Vela WG standalone. Questo repository distribuisce i pacchetti e le informazioni di aggiornamento. Il codice applicativo è mantenuto separatamente.

Progetto indipendente da NordVPN e WireGuard. Le licenze dei componenti di terze parti accompagnano le release.
