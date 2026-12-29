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
4. Im Webinterface unter **Einstellungen → Beitritts-Tokens** das Setup laden und den ersten PC aufnehmen.

Verwaltet wird der Server danach über **WinFleet-Verwaltung** im Startmenü und das Webinterface. Das Menü erklärt jeden Schritt, und jede Seite des Webinterface hat eine Hilfe (Knopf **?**).

Ausführlich, mit Sicherung, Wiederherstellung, Updates und den Befehlen für die Kommandozeile: [Kurzanleitung](Kurzanleitung.md).

## Echtheit prüfen

Jede Version ist mit dem Release-Schlüssel des Herausgebers signiert. Der Server nimmt Agent, Setup und Updates nur mit gültiger Signatur an, und jeder PC prüft jede neue Agent-Version selbst noch einmal. In der Beschreibung jeder Version stehen die SHA-256-Werte von Paket, Server und Setup (`winfleet-agent-<version>.msi`). Bevor das Setup zum ersten Mal auf PCs geht, den Wert im Webinterface (**Beitritts-Tokens**) mit dem Wert hier vergleichen: Ein übernommener Server könnte auch seine eigene Anzeige fälschen.

## Datenschutz der Update-Prüfung

Der Server fragt einmal am Tag die Datei `vorschau.json` bzw. `aktuell.json` aus diesem Repository ab und lädt ein neues Paket von hier. Dabei geht nichts über den Server mit: keine Kennung, keine Zahl der PCs, keine Version. GitHub sieht wie bei jedem Download die IP-Adresse. Die Prüfung lässt sich im Webinterface unter **WinFleet-Updates**, „Suche und Quelle“, abschalten oder auf einen eigenen Ordner bzw. eine Freigabe umstellen; installiert wird nie von allein.

## Lizenz

Versionen nach 0.10.10 sind freie Software unter der Open-Source-Lizenz für die Europäische Union (EUPL), Version 1.2: [LICENSE.txt](LICENSE.txt). Nutzen, ändern und weitergeben ist erlaubt, auch in Firmen; wer WinFleet weitergibt, gibt Lizenz und Quellcode mit. Ihr Quellcode steht in [WinFleet-Quellcode](https://github.com/Schlotti73/WinFleet-Quellcode) unter dem Tag `v<version>`. Für Versionen bis 0.10.10 gilt die Lizenz in ihrem Paket. Die Lizenzen der mitgelieferten Bestandteile stehen in `DRITTANBIETER.txt` im Paket.

## Privates Projekt, Nutzung auf eigene Gefahr

WinFleet gibt eine Privatperson kostenlos, ohne Gewinnabsicht und außerhalb einer Geschäftstätigkeit heraus. Es gibt keinen Anspruch auf Hilfe oder Updates.

WinFleet greift tief in Windows ein: Es installiert Updates, installiert und entfernt Programme und startet PCs neu. Dabei können Programme ausfallen und Daten verloren gehen. Die Datensicherung von WinFleet darf nie die einzige Kopie wichtiger Daten sein. Vor dem Einsatz bitte an wenigen Rechnern prüfen. Der Einrichtungsassistent der Versionen nach 0.10.10 zeigt diese Hinweise und verlangt die Zustimmung zur Lizenz.

## Fehler melden

Bitte unter **Issues**, mit dem Diagnosepaket aus dem Menü des Servers (**Diagnosepaket erstellen**). Es enthält keine Datenbank, keine Schlüssel und keine Tokens; das Menü zeigt vor dem Speichern, was drin ist. Issues sind öffentlich, und die Protokolle im Paket nennen Namen und IP-Adressen der PCs: vor dem Hochladen bitte ansehen und Vertrauliches entfernen.
