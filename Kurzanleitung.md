# WinFleet: Kurzanleitung

Für Admins, die WinFleet einrichten und betreiben. Gilt für WinFleet 0.9.17 und neuer; was erst ab einer späteren Version gilt, steht dabei.

WinFleet besteht aus einem Server unter Windows und einem Agent auf jedem PC. Der Agent läuft als Dienst unter SYSTEM und holt sich Aufträge beim Server ab. Der Server kann nur Befehle aus einer festen Liste schicken, nie eigenen Code. Neue Versionen nimmt ein PC nur an, wenn sie mit dem Release-Schlüssel des Herausgebers signiert sind.

Alles Wichtige geht über das **Menü** des Servers und das Webinterface. Das Menü startet beim ersten Mal per Doppelklick auf `winfleet-server.exe`, danach über **WinFleet-Verwaltung** im Startmenü. Später immer diesen Weg nehmen, nicht die Datei im Download-Ordner: Updates gehen nur aus der Programmdatei des Dienstes (ab 0.9.18 weist das Menü darauf hin). Fehlt der Eintrag im Startmenü, etwa weil der Server ohne den Assistenten eingerichtet wurde, legt ihn das nächste Server-Update an; bis dahin geht ein Doppelklick auf `C:\Program Files\WinFleet\winfleet-server.exe`. Die Befehle für PowerShell stehen für Versierte im Anhang.

## 1. Was du brauchst

| Teil | Datei | Herkunft |
|---|---|---|
| Paket | `winfleet-<version>.zip` mit Server, Agent, Setup (MSI), Laufzeitpaket, Signaturen, `LICENSE.txt` und `DRITTANBIETER.txt` | [WinFleet-Releases](https://github.com/Schlotti73/WinFleet-Releases), Abschnitt **Releases**, die neueste Version |
| Setup für die PCs | `winfleet-agent-<version>.msi` | im Webinterface unter **Einstellungen → Beitritts-Tokens**, sobald der Agent freigegeben ist |
| Datensicherung ohne Server lesen, nur im Notfall | `winfleet-restore-<version>.exe` | [WinFleet-Releases](https://github.com/Schlotti73/WinFleet-Releases), neben dem Paket |

- **Server:** ein Windows-Rechner (x64), der dauerhaft läuft, mit festem Namen im Netz. Ein Alias wie `winfleet.firma.lan` ist besser als der Rechnername: Die PCs merken sich die Adresse beim Beitritt, mit dem Alias kann der Server später umziehen.
- **PCs:** Windows 11 x64 mit winget (App Installer). Auf anderen Systemen bricht das Setup ab.
- **Netz:** Die PCs erreichen den Server auf TCP 8443, Admins das Webinterface auf TCP 8444. WinFleet ist für das LAN gedacht, nicht für Zugriff von außen.

Wer ganz sicher gehen will, vergleicht vor dem Entpacken den SHA-256 des Pakets mit dem Wert in der Beschreibung der Version auf GitHub (`Get-FileHash .\winfleet-<version>.zip` in PowerShell). Den Inhalt prüft der Server ohnehin: Agent, Setup und spätere Updates nimmt er nur mit gültiger Signatur an.

## 2. Server einrichten

1. Das Paket in einen Ordner entpacken, etwa `Downloads\winfleet-<version>` (Rechtsklick auf die Zip-Datei → **Alle extrahieren**).
2. `winfleet-server.exe` doppelklicken und die Rückfrage der Benutzerkontensteuerung mit **Ja** bestätigen. Weil auf dem Rechner noch kein Server läuft, startet der **Einrichtungsassistent**. Warnt Windows vor einer unbekannten App, über **Weitere Informationen** → **Trotzdem ausführen** starten.
3. Zeigt der Assistent Hinweise zur Nutzung, sie lesen und die **Lizenz annehmen** (der ganze Text lässt sich anzeigen); ohne Zustimmung ändert er nichts. Danach **Neuen Server einrichten** wählen (oder **aus einer Sicherung wiederherstellen**, Abschnitt 6).
4. **Namen** festlegen. Der Assistent schlägt `winfleet.<domäne>`, den vollen Rechnernamen, den Rechnernamen und die IP-Adressen vor. Der erste Name ist wichtig: Die PCs merken ihn sich dauerhaft. Gibt es den Alias im DNS noch nicht, die IT bitten, ihn auf diesen Rechner zeigen zu lassen, oder den Rechnernamen an die erste Stelle setzen. Ohne eigenes DNS (etwa in einem kleinen Büro oder einer Testumgebung) den Rechnernamen nehmen und vorher auf einem PC prüfen, dass er ihn findet: In der Eingabeaufforderung zeigt `ping <Rechnername>` in der ersten Zeile die IP-Adresse des Servers. Dass danach keine Antwort kommt, ist normal, denn die Firewall von Windows blockt Ping.
5. Der Assistent kopiert das Programm nach `C:\Program Files\WinFleet\`, legt **WinFleet-Verwaltung** im Startmenü an, öffnet die Firewall für 8443 und 8444, richtet den Dienst ein und wartet, bis der Server läuft. Der Server legt dabei die eigene Zertifizierungsstelle (CA), die Datenbank und den TOTP-Schlüssel an und schützt den Datenordner `C:\ProgramData\WinFleet\data`.
6. Auf dem Desktop liegt danach **WinFleet-Einrichtung.txt** mit Adresse, Fingerabdruck der CA und dem einmaligen Link für das erste Konto. Den Fingerabdruck notieren; er dient später zum Vergleich nach einer Wiederherstellung.
7. Der Assistent bietet noch an: den Agent aus dem Paket zu importieren und freizugeben (dann bietet die Token-Seite sofort das Setup an), das CA-Zertifikat für die Admin-PCs auf den Desktop zu legen und die Sicherung einzurichten (Abschnitt 5). Alles drei ist empfohlen.

Danach startet das Menü. Später kommt man über **WinFleet-Verwaltung** im Startmenü hinein.

## 3. Erstes Konto und Browser

1. Den Link aus **WinFleet-Einrichtung.txt** im Browser öffnen, auf dem Server oder einem Admin-PC. Name und Passwort (mindestens 12 Zeichen) festlegen und den QR-Code mit einer Authenticator-App scannen (etwa Microsoft Authenticator oder Google Authenticator). Die Wiederherstellungscodes ausdrucken oder im Passwortmanager ablegen: Ohne Handy sind sie der einzige Weg ins Konto. Danach die Datei löschen; der Link ist wie ein Passwort.
2. Weitere Admins bekommen einen eigenen Link: Menü → **Admin einladen**. Jedes Konto hat volle Rechte. Derselbe Punkt ist der Notzugang, wenn niemand mehr hineinkommt.

**Browserwarnung:** Das Webinterface nutzt ein Zertifikat der eigenen CA. Bis es eingetragen ist, warnt der Browser; für den ersten Besuch kann man die Warnung mit **Erweitert** → **Weiter zu …** übergehen. Damit sie verschwindet: Menü → **Adressen und CA-Zertifikat** → `winfleet-ca.cer` auf den Desktop legen, auf jeden Admin-PC kopieren, doppelklicken, **Zertifikat installieren**, **Lokaler Computer**, **Vertrauenswürdige Stammzertifizierungsstellen**. Nur auf Admin-PCs: Diese CA kann Zertifikate für beliebige Namen ausstellen, und wer `ca.key` hätte, könnte sich dort als beliebige Webseite ausgeben. `ca.key` verlässt den Server nur in verschlüsselten Sicherungen.

## 4. PCs aufnehmen

1. Im Webinterface unter **Einstellungen → Beitritts-Tokens** das Setup herunterladen. Die Seite bietet das MSI der freigegebenen Version an, mit SHA-256. Der Server liefert es nur aus, wenn es zu seinem signierten Manifest passt, und vermerkt jeden Download als `setup.download` im **Audit-Log**. Vor der ersten Installation einer neuen Version den SHA-256 auf der Seite mit dem Wert in der Beschreibung der Version auf GitHub vergleichen. Wer ganz sicher gehen will, prüft auch die geladene Datei selbst, denn ein übernommener Server könnte seine eigene Anzeige fälschen: `Get-FileHash .\winfleet-agent-<version>.msi` in PowerShell.

2. Ein Token erstellen. Es gilt für genau einen PC und standardmäßig 24 Stunden. Die Seite zeigt den fertigen Aufruf mit Dateinamen, Adresse, Fingerabdruck und Token, aber nur dieses eine Mal: Der Server speichert das Token nur als Hash. Wer den PC später einrichtet, sichert das Token; den Befehl dazu zeigt die Seite dauerhaft als **Befehl für den PC (Vorlage)** mit dem Platzhalter `<TOKEN>`. Ist ein Token verloren, es in der Liste zurückziehen und ein neues erstellen.
3. Auf dem PC: das MSI in den Ordner **Downloads** legen. Am einfachsten öffnet man das Webinterface gleich auf dem PC und lädt es dort; dann landet es von selbst in **Downloads**. PowerShell als Administrator öffnen (Rechtsklick auf **Start** → **Terminal (Administrator)**) und den Aufruf von der Token-Seite einfügen. Er sucht das MSI im aktuellen Ordner und in **Downloads** und sieht so aus:

   ```powershell
   $msi = Get-ChildItem -Path ., "$env:USERPROFILE\Downloads" -Filter 'winfleet-agent-<version>.msi' -ErrorAction SilentlyContinue | Select-Object -First 1
   if (-not $msi) { throw 'winfleet-agent-<version>.msi nicht gefunden. …' }
   $p = Start-Process msiexec -Wait -PassThru -ArgumentList @(
     '/i', "`"$($msi.FullName)`"",
     'SERVER=https://winfleet.firma.lan:8443', 'CAFP=<Fingerabdruck>', 'TOKEN=<Token>',
     '/qn', '/l*v', "`"$env:TEMP\winfleet-msi.log`"")
   $p.ExitCode        # 0 = gelungen
   ```

   Bis 0.9.17 zeigt die Token-Seite den Aufruf ohne die Suche: Dann vorher in den Ordner des MSI wechseln (`cd $env:USERPROFILE\Downloads`). Enthält der Benutzername ein Leerzeichen, scheitert dieser ältere Aufruf mit Exitcode 1639; dann den Aufruf von oben nehmen.

   Mit `/qn` zeigt `msiexec` keinen Fehler an; deshalb Exitcode und Log. Bei 1603 nennen die Zeilen mit `WinFleet:` im Log den Grund, etwa ein Token im falschen Format oder einen Server, der nicht erreichbar ist. Das Token steht nicht im Installationslog. Der Agent prüft die CA gegen den Fingerabdruck, bevor er das Token sendet.
4. Nach ein bis zwei Minuten erscheint der PC unter **PCs**. Gleich nach dem Beitritt lädt er oft veraltete Defender-Definitionen nach; der erste Auftrag wartet dann kurz.
5. PCs in Gruppen einteilen (**Einstellungen → Gruppen**) und unter **Einstellungen → Zeitpläne** Wartungsfenster und Neustart-Regeln festlegen. Ob, wann und was die PCs sichern, steht unter **Einstellungen → Sicherungsvorgaben**. Geerbte Werte sind gesperrt; zum Ändern das Häkchen **erben** wegnehmen. Die Fenster der Gruppen gestaffelt legen, damit ein fehlerhaftes Update nicht alle PCs zugleich trifft. Eine eigene Gruppe für einige Test-PCs ist die erste Stufe für neue Agent-Versionen (Abschnitt 8).

**PC entfernen oder sperren:** PC-Detail → **Sperren**. Das Zertifikat gilt ab sofort nicht mehr, offene Aufträge werden abgebrochen. Für einen neuen Beitritt braucht der PC ein neues Token. Gesperrte PCs blendet die Liste aus; **gesperrte anzeigen** im Filter holt sie zurück. Erst ein gesperrter PC lässt sich im PC-Detail mit **PC löschen** ganz entfernen, mit Aufträgen, Läufen, Inventar und eigenen Einstellungen; das Audit-Log bleibt. Den Agent auf dem PC selbst entfernt das nicht: dort unter Einstellungen → Apps deinstallieren.

**Neuer PC mit gleichem Namen:** Jeder Beitritt ergibt einen neuen Eintrag mit eigener ID, auch beim selben Namen. Gruppe und PC-eigene Einstellungen kommen nicht vom alten Eintrag mit; beides neu setzen.

**Windows neu aufgesetzt, Daten aus der Datensicherung zurück:**

1. Den neuen PC beitreten lassen (oben) und die Sicherung für ihn einschalten.
2. Den alten Eintrag **sperren**. Seine Stände bleiben erhalten.
3. Jeden Nutzer einmal am neuen PC anmelden, damit sein Profil da ist.
4. Im PC-Detail des neuen PCs → Sicherung → **Alter PC …** den alten zuordnen.
5. Am neuen PC in einer PowerShell als Administrator:

   ```powershell
   & "$env:ProgramFiles\WinFleet\winfleet-agent.exe" restore-allow
   ```

   Heißt ein Profilordner unter `C:\Users` jetzt anders, je Nutzer `-user alt=neu` anhängen, etwa `-user anna=anna.schmidt`. Das gilt 24 Stunden; `restore-allow -off` beendet es früher.
6. Auf der Seite **Alter PC** einen Stand durchsuchen, die gewünschten Ordner markieren und über der Liste **An den alten Ort …** wählen, höchstens 50 auf einmal. Vorhandenes bleibt; liegt am Ziel schon etwas anderes, kommt die gesicherte Fassung nach `C:\WinFleet-Wiederherstellung`. AppData kommt nur mit, wenn ein Ordner darin gewählt ist. Programme installiert WinFleet nicht mit; das geht unter **Software**.

## 5. Sicherung

Eine Sicherung enthält Datenbank, CA, TOTP-Schlüssel und Releases, also alles für einen neuen Server, den die PCs ohne Neuinstallation annehmen. Sie ist mit einer Passphrase verschlüsselt.

1. Menü → **Sicherung einrichten**: Passphrase festlegen (mindestens 12 Zeichen) und zusätzlich im Passwortmanager ablegen; ohne sie lässt sich keine Sicherung öffnen. Danach den Ordner für die tägliche Sicherung angeben. Er darf nicht im Datenordner und nicht auf dessen Datenträger liegen; am besten eine Freigabe. Die Dateien regelmäßig zusätzlich außer Haus kopieren.
2. Der Dienst sichert täglich ab 03:00, holt einen verpassten Termin nach dem Start nach, versucht es nach einem Fehlschlag stündlich erneut und behält 14 Stände. Ältere löscht er selbst, aber nur seine eigenen (`winfleet-JJJJMMTT-HHMMSS.wfbak`).
3. Am nächsten Morgen prüfen: Im **Audit-Log** steht `server.backup` vom Nutzer `dienst`, ein Fehlschlag als `server.backup-failed`. Die Seite **Speicher** zeigt den Stand. Ist die letzte Sicherung älter als 2 Tage, erscheint „Serversicherung veraltet“ unter „Braucht Aufmerksamkeit“.
4. Vor einem Eingriff von Hand: Menü → **Jetzt sichern**.
5. Festplatten im Blick behalten: Ab 0.12.1 prüft der Server einmal am Tag, was Windows über seine Festplatten und die der Datensicherung weiß, und zeigt es auf der Seite **Speicher**. Steht dort „bald ersetzen“, die Platte tauschen; bei wiederholten Zugriffen zuerst Kabel und Stromversorgung prüfen und USB-Platten direkt am Server anschließen, nicht über Hub oder Dockingstation. Netzlaufwerke prüft WinFleet nicht.
6. Mail bei Problemen (empfohlen), etwa bei überfälliger Sicherung, einer auffälligen Festplatte, einem verfügbaren Update oder einem gescheiterten Server-Update: einrichten im Anhang, `notify-mail`.

## 6. Wiederherstellung

**Einzelne Dateien eines PCs:** PC-Detail → Sicherung → **Durchsuchen**. Links steht der Ordnerbaum, rechts der Inhalt.

- **Anderer Tag:** mit **älter** und **neuer** blättern oder ein Datum wählen; der Ordner bleibt derselbe.
- **Frühere Fassung:** **n Fass.** hinter einer Datei zeigt alle Fassungen, ähnlich den Vorgängerversionen von Windows.
- **Ort unbekannt oder gelöscht:** **Suche in allen Ständen**, etwa `rechnung 2025` oder `*.docx`, auf Wunsch nur gelöschte Dateien oder ein Zeitraum.
- **Zurückholen:** **Herunterladen** im Browser oder **Zurückschreiben** auf den PC nach `C:\WinFleet-Wiederherstellung`, dort nur für Administratoren lesbar. Mehrere Einträge eines Ordners lassen sich markieren.

Nach einem Update des Servers liest er die vorhandenen Stände im Hintergrund ein. Bis er fertig ist, reagieren ältere Stände langsamer, und die Suche nennt, wie viele noch fehlen.

**Dateien der PCs, wenn der Server und seine Sicherung fehlen:** Die Platte mit der Datensicherung oder ihre Kopie an einen Rechner anschließen und `winfleet-restore-<version>.exe` in einer PowerShell starten. Das Programm fragt den Wiederherstellungscode vom Druckblatt ab und liest nur:

```powershell
.\winfleet-restore-<version>.exe list -repo F:\WinFleet-Backup
.\winfleet-restore-<version>.exe restore -repo F:\WinFleet-Backup -to D:\Zurueck <stand> C:\Users\anna\Documents
```

`list` zeigt die Stände mit ihrer ID. Laden Sie das Programm am besten jetzt schon und legen Sie es zum Druckblatt. Läuft der Server noch, geht alles im Webinterface.

**Virtuelle Maschine auf einem anderen Hyper-V-Host starten:** Auf dem neuen Host die Platte mit der Datensicherung anschließen und eine PowerShell **als Administrator** öffnen. Den fertigen Aufruf mit Stand und VM zeigt auch das Webinterface: **Sicherung** → Virtuelle Maschinen → Name der VM. Dort stehen auch alle ihre Dateien und Stände.

```powershell
.\winfleet-restore-<version>.exe vms -repo F:\WinFleet-Backup <stand>
.\winfleet-restore-<version>.exe vm -repo F:\WinFleet-Backup -to D:\VMs\Buchhaltung <stand> Buchhaltung
```

Die VM läuft danach aus dem Zielordner; er muss also bleiben. Sie startet nicht von selbst: Hinweise lesen, in den Einstellungen einen virtuellen Switch wählen, dann starten. Läuft die alte VM noch, nie beide zugleich im selben Netz. Einzelne Dateien aus einer VM holt `vm-files` statt `vm`: Es hängt die Festplatten schreibgeschützt ein, bis Sie die Eingabetaste drücken.

**Auf einem neuen Rechner:** Paket entpacken, `winfleet-server.exe` doppelklicken, im Assistenten **Server aus einer Sicherung wiederherstellen** wählen und die `.wfbak` ins Fenster ziehen. Die Passphrase wird abgefragt. Bei den Namen dieselben wie beim alten Server angeben, zuerst den Alias; ab 0.10.12 schlägt der Assistent sie aus der Sicherung vor.

**Auf demselben Server:** Menü → **Wiederherstellen aus einer Sicherung**. Der Dienst wird kurz gestoppt; der jetzige Datenordner bleibt umbenannt daneben liegen (`data.vor-wiederherstellung-…`) und kann gelöscht werden, wenn alles läuft.

Danach:

1. Den angezeigten Fingerabdruck der CA mit dem notierten vergleichen.
2. Den Alias im DNS auf den neuen Server zeigen lassen. Die PCs verbinden sich mit der Adresse aus ihrem Beitritt.
3. Menü → **Sicherung einrichten** und die Passphrase erneut setzen, denn sie gehört nicht zur Sicherung (ab 0.10.12 fragt WinFleet gleich nach dem Wiederherstellen danach). Zeitplan und Mail kommen mit der Sicherung zurück.
4. Unter **PCs** prüfen, ob sich alle PCs wieder melden (spätestens nach ein paar Minuten).

## 7. Geheimnisse

| Was | Wo | Was passiert ohne |
|---|---|---|
| Passphrase der Sicherung | Passwortmanager und versiegelt auf Papier | Sicherungen sind wertlos |
| Sicherungsdateien | Sicherungsziel und außer Haus | Bei Verlust des Servers müssen alle PCs neu beitreten |
| CA-Schlüssel und TOTP-Schlüssel | nur im Datenordner des Servers und in den Sicherungen | wie oben |
| TOTP und Wiederherstellungscodes | Authenticator-App und Passwortmanager jedes Admins | Ein anderer Admin muss ein neues Konto einladen |
| `WinFleet-Einrichtung.txt` | nur bis zum ersten Konto auf dem Desktop, danach löschen | Wer den Link hat, kann ein Konto mit vollen Rechten anlegen, solange er gilt |

Einen Release-Schlüssel braucht ein Admin nicht: Signiert wird beim Herausgeber, der Server prüft nur. Der Menüpunkt **Agent-Version hier am Server signieren** ist allein für den Herausgeber gedacht.

## 8. Laufender Betrieb

- **Offene Updates sehen:** Jeder PC sucht einmal am Tag nach Windows-Updates und Programm-Updates, ohne sie zu installieren. Die **Übersicht** zeigt beide Zahlen oben und je PC; ein Klick auf die Zahl oben öffnet **Offene Updates** mit jedem Update und den betroffenen PCs. Die Knöpfe dort führen zur Bestätigung, vorher startet nichts. Im PC-Detail sucht **Jetzt suchen** sofort nach Windows-Updates.
- **Windows-Updates auswählen:** Unter **Offene Updates** (für alle betroffenen PCs) oder im PC-Detail (für diesen PC) haken Sie an, was installiert werden soll, dann **Ausgewählte installieren …**. Die Bestätigung zeigt je PC die Updates; installiert werden genau diese. Offene Updates sind vorgewählt; was Sie abwählen, holt der nächste geplante Lauf nach.
- **Treiber, optionale und Funktionsupdates:** Sie stehen getrennt unter **Optional** und werden nie von selbst installiert. Ein Funktionsupdate bringt eine neue Windows-Version: Prüfen Sie vorher die Sicherung, die in der Bestätigung steht, und beginnen Sie mit einem PC. Fehlen die Häkchen, ist der Agent auf dem PC zu alt oder hat seit seinem Update noch nicht gesucht.
- **Ein Update dauerhaft verhindern:** **Ausnehmen …** an der Zeile des Updates. Bei Treibern und anderen Updates ohne KB-Nummer gilt das nur für genau diese Fassung.
- **Windows installiert nicht mehr von selbst:** WinFleet schaltet die automatische Installation durch Windows auf jedem PC ab, damit nur im Wartungsfenster oder per Klick installiert wird. Im PC-Detail steht unter **Windows Update**, ob das wirkt; lässt sie sich nicht abschalten, meldet es die Übersicht. Beim Entfernen des Agents gilt wieder die alte Einstellung.
- **Sicherung verfolgen:** Solange ein PC sichert, zeigt die Übersicht unter **Laufende Sicherungen** Fortschritt, Tempo und Restzeit. Die erste Sicherung kann mehrere Fenster brauchen; der Balken beginnt dann jedes Mal vorn, schon Hochgeladenes wird aber nicht noch einmal übertragen. Ein Klick auf einen Lauf im PC-Detail zeigt Mengen, Tempo und was nicht gesichert wurde.
- **Sicherung abbrechen:** Bremst eine laufende Sicherung gerade, hält **Abbrechen …** in der Übersicht oder im PC-Detail sie nach einer Rückfrage an, spätestens nach 2 Minuten. Es wird nichts gelöscht, und Hochgeladenes wird nicht noch einmal übertragen. Der PC sichert erst im nächsten Sicherungsfenster wieder oder mit **Jetzt sichern**. Der Knopf fehlt, solange der Agent auf dem PC zu alt ist.
- **Wie viel Platz ein Programm braucht:** Das Inventar im PC-Detail zeigt je Programm die Größe, die sein Installer angibt; sie kann von der Belegung auf der Platte abweichen. **Fehlende Größen messen** lässt den PC die Ordner der Programme ohne Angabe selbst messen. „–“ bleibt, wenn kein eigener Ordner bekannt ist.
- **Ein nicht verwaltetes Programm entfernen:** Im Inventar des PCs steht bei Programmen, die nicht aus winget stammen, **Entfernen …**, wenn sie sich ohne Rückfragen am PC entfernen lassen. WinFleet verlangt den Namen des Programms als Bestätigung und warnt, wenn es nach Treiber, Laufzeitbibliothek oder Virenschutz aussieht oder jemand angemeldet ist. Es kann das Programm danach nicht wieder installieren. Steht dort „nur am PC entfernbar“, geht es nur vor Ort unter Einstellungen → Apps. Der Knopf fehlt, solange der Agent auf dem PC zu alt ist.
- **Den Nutzern zeigen, was WinFleet tut:** Unter **Einstellungen → Symbol im Infobereich** lässt sich für alle, je Gruppe oder je PC ein Symbol neben der Uhr einschalten; ab Werk ist es aus. Es zeigt, ob WinFleet bereit ist, arbeitet, einen Neustart braucht oder den Server nicht erreicht; ein Klick öffnet laufende Aufgabe, Sicherung mit Restzeit, letzte und nächste Läufe. Es zeigt nur an: Die Nutzer können damit nichts auslösen oder anhalten, und es meldet sich nie von selbst. Windows legt es zuerst hinter den Pfeil **^** neben der Uhr; von dort lässt es sich in die Taskleiste ziehen. Nach dem Einschalten des PCs erscheint es erst nach etwa zwei Minuten. **Mit technischen Einzelheiten** sieht jeder Nutzer des PCs auch Fehlercodes, fehlende Updates und Logzeilen mit Dateipfaden und Namen; am besten nur für die Fehlersuche einschalten. Ältere Agents zeigen kein Symbol; auf der PC-Seite steht, ab welcher Version.
- **Sicherung und Microsoft Defender:** Defender prüft jede Datei mit, die der Agent liest, und bremst damit die Sicherung. Bei der ersten Sicherung nimmt sich der Agent deshalb selbst bei Defender aus und entfernt die Ausnahme danach wieder. Unter **Einstellungen → Sicherung → Agent bei Defender ausnehmen** lässt sich das für jede Sicherung einschalten. Solange die Ausnahme gilt, prüft Defender nicht, was der Agent liest; Schadsoftware kann also unbemerkt in den Stand kommen. Alle anderen Programme prüft er weiter.
- **Admin verlässt das Team oder Handy verloren:** Menü → **Konto sperren oder entsperren**; alle Sitzungen enden sofort.
- **Etwas stimmt nicht:** Menü → **Zustand prüfen** zeigt Dienst, Ports, PCs, Update und Befunde der Datensicherung. Für eine Fehlermeldung Menü → **Diagnosepaket erstellen**: Es zeigt vorher, was drin ist, und enthält weder Datenbank noch Schlüssel noch Tokens. Es enthält aber Protokolle mit Namen und IP-Adressen der PCs; vor dem Anhängen an eine öffentliche Meldung auf GitHub durchsehen.
- **Neue Agent-Version in Stufen verteilen:**
  1. Unter **WinFleet-Updates** zuerst an die Gruppe mit den Test-PCs.
  2. An alle erst, wenn auf jedem Test-PC danach ein Lauf im Wartungsfenster ohne neue Fehler fertig ist, meist am nächsten Tag.
  3. Bei einem dringenden Sicherheitsupdate genügt derselbe Tag, wenn auf mindestens einem Test-PC ein Lauf von Hand (**Jetzt ausführen**) fertig ist.

  WinFleet setzt diese Regel nicht selbst durch; sie liegt beim Admin. Eine Version, die den Server nicht innerhalb von 5 Minuten erreicht, setzt der PC selbst zurück.
- **Alte Agent-Versionen** löscht der Server täglich und nach jedem Import von selbst, samt Setup. Es bleiben die 3 neuesten, die letzten 2 freigegebenen und was ein offenes Update oder ein älterer PC als Zwischenschritt noch braucht. Eine ältere Version, die Sie bewusst importieren, bleibt 7 Tage. Warum eine Version noch da ist, steht unter **WinFleet-Updates**, „Ältere Versionen“. Vorher ansehen: `wfs release cleanup -data $data -dry-run`.
- **Server aktualisieren:** Der Server sucht einmal am Tag nach einem neuen Paket, lädt es nach `data\updates\` und prüft Signatur und Prüfsummen. Ist eines da, steht in der **Übersicht** „WinFleet … ist verfügbar“. Unter **WinFleet-Updates** stehen Inhalt, Hinweise und der jeweils nächste Schritt; **Jetzt installieren** importiert Agent, Laufzeitpaket und Setup (freigeben und verteilen danach auf derselben Seite) und tauscht den Server: Dienst stoppen, Datenbank und Programm sichern, neues Programm, Dienst starten. Antwortet der neue Server nicht binnen 2 Minuten, springt er von allein zurück, samt Datenbank. Das Webinterface ist dabei etwa eine Minute nicht erreichbar. Installiert wird nie von allein.

  Unter **WinFleet-Updates**, „Suche und Quelle“, lassen sich die Suche abschalten, der Kanal wählen (vor 1.0.0 gibt es nur `vorschau`) und eine andere Quelle eintragen, für einen Server ohne Internet etwa `\\nas\winfleet` mit `vorschau.json`, `.sig` und dem Paket darin. Ein Proxy kommt aus `HTTPS_PROXY` des Dienstes. Die Abfrage schickt nichts über den Server mit.

  Im Menü: **Update installieren**, **Nach Updates suchen**, **Update aus Datei übernehmen** (für einen Server ohne Internet: Zip vom Stick ins Fenster ziehen) und **Vorige Version wiederherstellen**. Aufbewahrt wird nur die vorige Version. Der Rücksprung stellt die Datenbank nur zurück, wenn das Update sie geändert hat, und sagt vorher, dass alles seit dem Update verloren geht. Das Protokoll eines Tauschs steht in `data\log\update.log`, das Ergebnis im Audit-Log (`update.install`, `update.done`, `update.rollback`, `update.revert`). Unter Linux und in Docker sucht der Server nur und meldet; die Datei bzw. das Image tauscht man von Hand.
- **Log des Servers:** `C:\ProgramData\WinFleet\data\log\server.log` (zusammen höchstens 10 MB). **Log eines PCs:** `C:\ProgramData\wus\log\agent.log`.
- **Was WinFleet nicht verwaltet:** Programme, die nur für einen Benutzer installiert sind, und Apps aus dem Microsoft Store. Maschinenweite Programme, die nicht aus winget stammen, zeigt das Inventar, aktualisiert sie aber nicht.

## Anhang: Kommandozeile für Versierte

Alle Punkte des Menüs gibt es auch als Befehl, in einer PowerShell als Administrator. `winfleet-server` ohne Argumente in der Konsole zeigt alle Befehle; `winfleet-server menu` startet das Menü.

```powershell
Set-Alias wfs 'C:\Program Files\WinFleet\winfleet-server.exe'
$data = 'C:\ProgramData\WinFleet\data'
```

Alle Befehle brauchen `-data $data` und eine Konsole als Administrator, weil der Datenordner sonst nicht lesbar ist. `Set-Alias` und `$data` gelten nur in der aktuellen Konsole.

### Server von Hand einrichten (statt Assistent)

Wer den Server so einrichtet, nimmt damit die Lizenz in `LICENSE.txt` an; bitte vorher auch die Hinweise zur Nutzung am Anfang der Datei lesen.

1. Programmdatei in einen geschützten Ordner kopieren. Der Dienst läuft als SYSTEM; `install` lehnt einen Ordner ab, den andere beschreiben können.

   ```powershell
   New-Item -ItemType Directory 'C:\Program Files\WinFleet' | Out-Null
   Copy-Item .\winfleet-server.exe 'C:\Program Files\WinFleet\'
   ```

2. Firewall öffnen:

   ```powershell
   New-NetFirewallRule -DisplayName 'WinFleet Agents' -Direction Inbound -Protocol TCP -LocalPort 8443 -Action Allow
   New-NetFirewallRule -DisplayName 'WinFleet Webinterface' -Direction Inbound -Protocol TCP -LocalPort 8444 -Action Allow
   ```

3. Dienst einrichten, mit allen Namen und IPs; der Alias zuerst:

   ```powershell
   wfs install -data $data -names winfleet.firma.lan,srv01,192.168.10.5
   wfs fingerprint -data $data
   ```

4. Release importieren und freigeben (aus dem entpackten Paket). Liegen `setup-<version>.json` mit `.sig` und das MSI im Ordner, übernimmt der Import auch das Setup:

   ```powershell
   wfs release import -data $data D:\Pfad\zu\winfleet-<version>
   wfs release approve -data $data <version>
   ```

5. Den einmaligen Einrichtungslink aus dem Log holen, weitere Admins einladen:

   ```powershell
   Select-String -Path "$data\log\server.log" -Pattern 'setup\?t='
   wfs invite -data $data -url https://winfleet.firma.lan:8444
   ```

6. CA-Zertifikat auf einem Admin-PC eintragen:

   ```powershell
   Copy-Item "$data\ca\ca.pem" \\admin-pc\c$\temp\winfleet-ca.cer        # auf dem Server
   Import-Certificate -FilePath C:\temp\winfleet-ca.cer -CertStoreLocation Cert:\LocalMachine\Root   # auf dem Admin-PC
   ```

### Server-Update

```powershell
wfs paket suchen -data $data            # sofort suchen
wfs paket status -data $data
wfs paket install -data $data           # das gefundene Paket
wfs paket install -data $data E:\winfleet-<version>.zip   # Paket vom Stick
wfs paket zurueck -data $data           # vorige Version
```

### Sicherung und Mail

```powershell
wfs backup-passphrase -data $data
wfs backup-schedule -data $data -dir E:\WinFleet-Sicherung -keep 14   # -at HH:MM ändert die Uhrzeit
wfs backup-schedule -data $data                                       # zeigt Uhrzeit, Ziel, Passphrase, letzten Stand
wfs backup -data $data -out E:\WinFleet-Sicherung\vor-eingriff.wfbak
wfs notify-mail -data $data -server smtp.firma.lan:587 -from winfleet@firma.lan -to admin@firma.lan -user winfleet
wfs notify-mail -data $data test
```

Bei `notify-mail` wird das Passwort des Mailkontos abgefragt und liegt danach nur im Datenordner. Ohne `-security` gilt STARTTLS, bei Port 465 TLS. Die Mail nennt nur Problem, PC-Name und Link, nie Dateinamen. `notify-mail off` schaltet sie ab.

### Wiederherstellen von Hand

Auf dem neuen Server Programm und Firewall wie oben, aber noch keinen Dienst. Dann in einen leeren Ordner wiederherstellen, Fingerabdruck vergleichen und den Dienst mit denselben `-names` einrichten:

```powershell
wfs restore -in E:\WinFleet-Sicherung\winfleet-20261221-030012.wfbak -data $data
wfs install -data $data -names winfleet.firma.lan,srv01
wfs backup-passphrase -data $data
```

### Konten

```powershell
wfs user list -data $data
wfs user disable -data $data <name> Handy verloren
wfs user enable -data $data <name>
```
