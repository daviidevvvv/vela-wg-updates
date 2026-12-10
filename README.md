# Vela WG - public update channel

Binary distribution repository for Vela WG, an independent native Windows WireGuard controller. Application source is maintained separately. This project is not affiliated with NordVPN or WireGuard.

## Install / update

Download the Windows x64 ZIP from [Releases](https://github.com/daviidevvvv/vela-wg-updates/releases) and extract both executables together in a new writable local NTFS directory. Install official WireGuard for Windows separately. Starting with RC7, open Vela > Impostazioni > Aggiornamenti > Controlla aggiornamenti. Keep the original root executables in their folder; the app selects signed newer versions internally.

This channel is a developer preview. The release manifest is signed with Ed25519; Windows Authenticode signing is not included. No persistent Vela kill switch or production installer is enabled. Live VPN and packet-leak validation remain pending.

## Feed

`channel.json` contains the exact signed release manifest and signature. The client pins the publisher key, checks a monotonic release sequence, size, SHA-256 and architecture of each executable before selecting it. The feed is advanced only after local Windows build/QA and verification of GitHub release assets. No Actions builds or automatic signing. Private source, credentials and VPN profiles are not distributed here.

Third-party license notices accompany each release. Upstream projects retain their respective licenses.
