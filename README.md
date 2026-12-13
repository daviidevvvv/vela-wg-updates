# Vela WG · Windows x64

## [⬇ Scarica Vela WG per Windows x64](https://github.com/daviidevvvv/vela-wg-updates/releases/download/standalone-14/Vela-WG-Setup-x64.exe)

**Un solo file per installare o aggiornare.** Scarica `Vela-WG-Setup-x64.exe` (26 MB). Include il motore VPN. Non occorre scegliere una variante.

1. Se usi già Vela WG, disconnetti la VPN ed esci dall’icona accanto all’orologio.
2. Apri il setup e conferma la richiesta di Windows.
3. Al termine cerca **Vela WG** nel menu Start.

Su un PC nuovo installa la 14. Sulla 13 conserva profili e motore. Se hai già la 14, usa **Impostazioni → Controlla adesso**. Il setup non converte le versioni portatili o i vecchi Pilot.

<details>
<summary>Verifica del download e dettagli tecnici</summary>

Il nome esatto è `Vela-WG-Setup-x64.exe`. Il file VelaVPN-Setup-x64.exe appartiene a un altro progetto. Gli altri eseguibili nella release servono all’aggiornamento interno.

SHA-256 del setup

`6bfbe42d6da604676a2b08c4790b6d20b2ae17eb0bf443e673c5a2327c75f8ba`

La firma Ed25519 separata di `Setup-14.json` copre il prefisso ASCII `VelaWG/offline-setup/v1`, un byte nullo e i byte del manifest. Chiave pubblica Ed25519 in esadecimale `edadee8a26212ec39f031b65c9fb4a5dc212201086eb038563cf16cc243bfa22`. Windows può mostrare autore sconosciuto perché manca la firma Authenticode. SHA256SUMS.txt riguarda i pacchetti di aggiornamento originali.

Verificati il riconoscimento delle versioni e il rifiuto dei file alterati. Il setup unificato deve ancora completare una prima installazione e un aggiornamento su PC reali.
</details>

[Storico delle versioni](https://github.com/daviidevvvv/vela-wg-updates/releases) · Il vecchio channel.json riguarda la versione portatile. Progetto indipendente da NordVPN e WireGuard. Le licenze dei componenti accompagnano le release.
