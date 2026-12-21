# WinFleet

> **Stand:** Noch keine Version für den Einsatz. Bis 1.0.0 gibt es hier nur Vorabversionen für einen Pilotbetrieb (Kanal `vorschau`).

WinFleet hält die Windows-PCs im eigenen Netz aktuell: Windows Update, Programme über winget und Defender, mit Wartungsfenstern, Neustart-Regeln, Ausnahmen und Berichten. Ein eigener Server im LAN verwaltet die PCs, ohne Cloud und ohne Konto bei einem Anbieter. Auf jedem PC läuft ein kleiner Agent als Dienst.

*English:* WinFleet keeps the Windows PCs in your own network up to date (Windows Update, winget, Defender) from a server in your LAN, without any cloud service. The program and its documentation are in German only.

## Voraussetzungen

- **Server:** ein Windows-Rechner (x64), der dauerhaft läuft, mit einem festen Namen im DNS; Linux und Docker gehen auch, dann ohne Menü und ohne Selbstupdate
- **PCs:** Windows 11 x64 mit winget (App Installer)
- **Netz:** Die PCs erreichen den Server auf TCP 8443, die Admins das Webinterface auf TCP 8444. WinFleet ist für das LAN gedacht, nicht für Zugriff aus dem Internet.

## Anfang

1. Unter **Releases** die neueste Version öffnen und `winfleet-<version>.zip` laden.
2. Wer ganz sicher gehen will, vergleicht den SHA-256 der Datei mit dem Wert in der Beschreibung der Version (`Get-FileHash .\winfleet-<version>.zip` in PowerShell).
3. Entpacken, `winfleet-server.exe` doppelklicken und die Rückfrage mit **Ja** bestätigen. Ein Assistent richtet den Server ein und legt `WinFleet-Einrichtung.txt` mit dem Link für das erste Konto auf den Desktop.
4. Im Webinterface unter **Beitritts-Tokens** das Setup laden und den ersten PC aufnehmen.

Verwaltet wird der Server danach über **WinFleet-Verwaltung** im Startmenü und das Webinterface. Das Menü erklärt jeden Schritt, und jede Seite des Webinterface hat eine Hilfe (Knopf **?**).

Ausführlich, mit Sicherung, Wiederherstellung, Updates und den Befehlen für die Kommandozeile: [Kurzanleitung](Kurzanleitung.md).

## Echtheit prüfen

Jede Version ist mit dem Release-Schlüssel des Herausgebers signiert. Der Server nimmt Agent, Setup und Updates nur mit gültiger Signatur an, und jeder PC prüft jede neue Agent-Version selbst noch einmal. In der Beschreibung jeder Version stehen die SHA-256-Werte von Paket, Server und Setup (`winfleet-agent-<version>.msi`). Bevor das Setup zum ersten Mal auf PCs geht, den Wert im Webinterface (**Beitritts-Tokens**) mit dem Wert hier vergleichen: Ein übernommener Server könnte auch seine eigene Anzeige fälschen.

## Datenschutz der Update-Prüfung

Der Server fragt einmal am Tag die Datei `vorschau.json` bzw. `aktuell.json` aus diesem Repository ab und lädt ein neues Paket von hier. Dabei geht nichts über den Server mit: keine Kennung, keine Zahl der PCs, keine Version. GitHub sieht wie bei jedem Download die IP-Adresse. Die Prüfung lässt sich im Webinterface unter **Server-Update** abschalten oder auf einen eigenen Ordner bzw. eine Freigabe umstellen; installiert wird nie von allein.

## Lizenz

Kostenlos nutzbar, auch in Firmen. Weitergabe nur unverändert und vollständig. Keine Gewähr, Nutzung auf eigenes Risiko. Der Quellcode ist nicht öffentlich. Einzelheiten in [LICENSE.txt](LICENSE.txt), die Lizenzen der mitgelieferten Bestandteile in `DRITTANBIETER.txt` im Paket.

## WinFleet unterstützen

WinFleet ist kostenlos. Wer die Weiterentwicklung unterstützen möchte, findet oben auf dieser Seite den Knopf **Sponsor** bzw. im Webinterface unter **Über WinFleet** den Link „Unterstützen“. Eine Zahlung ist freiwillig; dafür gibt es keine Gegenleistung und keinen Anspruch auf Hilfe.

## Fehler melden

Bitte unter **Issues**, mit dem Diagnosepaket aus dem Menü des Servers (**Diagnosepaket erstellen**). Es enthält keine Datenbank, keine Schlüssel und keine Tokens; das Menü zeigt vor dem Speichern, was drin ist.
