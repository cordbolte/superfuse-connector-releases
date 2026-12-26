# Superfuse Connector

Der Superfuse Connector ist ein kleines Programm für den Arbeitsplatz-Rechner. Über ihn druckt
[Superfuse](https://superfuse.io) Etiketten und Belege ohne Druckdialog und liest Waagen aus. Der Connector ist nur auf
dem eigenen Rechner erreichbar, und nur die Superfuse-Adressen, die Sie im Connector eintragen, dürfen ihn nutzen.

## Herunterladen

Die aktuelle Version steht unter [Releases](https://github.com/cordbolte/superfuse-connector-releases/releases/latest)
bei „Assets“:

| System | Datei |
|---|---|
| Windows (64 Bit) | `Superfuse.Connector_<Version>_x64-setup.exe` |
| Mac mit Apple-Chip (M1 und neuer) | `Superfuse.Connector_<Version>_aarch64.dmg` |
| Mac mit Intel-Prozessor | `Superfuse.Connector_<Version>_x64.dmg` |
| Linux | `Superfuse.Connector_<Version>_amd64.AppImage` (oder `.deb` für Debian/Ubuntu) |

Die `.msi` installiert für alle Benutzer des Rechners und ist für die Verteilung durch die IT gedacht; ihre Updates
fragen jedes Mal nach Administratorrechten. Normalerweise nehmen Sie die `-setup.exe`. Die übrigen Dateien (`.sig`,
`.tar.gz`, `latest.json`) braucht nur die automatische Aktualisierung.

## Installieren

Der Connector ist noch nicht mit einem Herstellerzertifikat signiert. Das Betriebssystem warnt deshalb beim ersten Start:

- **Windows:** „Der Computer wurde durch Windows geschützt“ → **Weitere Informationen** → **Trotzdem ausführen**.
- **Mac:** Die `.dmg` öffnen und die App in den Ordner „Programme“ ziehen. Beim ersten Start meldet macOS, die App könne
  nicht geöffnet werden. Dann **Systemeinstellungen** → **Datenschutz & Sicherheit** → im Abschnitt „Sicherheit“ **Dennoch öffnen**.
- **Linux:** Die `.AppImage` ausführbar machen (`chmod +x`) und starten, oder die `.deb` installieren.

Läuft auf dem Rechner noch die Vorversion „Device Agent“ (`deviceagent`), diese vorher entfernen, sonst startet der
Connector nicht.

## Einrichten

Nach dem Start erscheint das Symbol „Superfuse Connector“ in der Taskleiste bzw. Menüleiste, und beim ersten Mal öffnet
sich das Einstellungsfenster. Später erreichen Sie es über das Symbol → **Einstellungen**, oder indem Sie den Connector
erneut starten.

1. **Adresse:** Unter „Superfuse“ die Adresse Ihres Arbeitsbereichs eintragen, etwa `https://ihrefirma.superfuse.io`,
   und **Adressen speichern**.
2. **Geräte:** Unter „Gefundene Anschlüsse“ stehen die installierten Drucker und seriellen Anschlüsse (Waagen) dieses
   Rechners. Beim gewünschten Gerät **Einrichten**, einen kurzen Namen vergeben (etwa `etikett` oder `waage`; nur
   Kleinbuchstaben, Ziffern, `-` und `_`) und speichern. Netzwerkgeräte (Drucker oder Waage mit IP-Adresse) legen Sie
   über **Gerät hinzufügen** an. Mit **Testen** prüfen Sie jedes Gerät direkt aus dem Connector.
3. **Koppeln:** In Superfuse unter **Einstellungen** → **Geräte** → **Arbeitsplatz** auf **Arbeitsplatz koppeln**
   klicken. Fragt der Browser, ob die Seite auf andere Apps oder Geräte zugreifen darf, erlauben Sie es. Am
   Rechner erscheint ein Dialog mit demselben sechsstelligen Code: **Erlauben**.

Die Namen der Geräte tragen Sie in Superfuse bei den Druckern und Waagen als **Gerätenamen** ein. Safari wird nicht
unterstützt; nutzen Sie Chrome, Edge oder Firefox.

Der Connector startet mit dem Rechner von selbst.

## Updates

Der Connector aktualisiert sich selbst. Liegt beim Start eine neue Version vor, wird sie sofort installiert. Im laufenden
Betrieb prüft er einmal am Tag und bietet ein Update über das Symbol an („Update auf … installieren“); er startet dabei
nie von selbst neu. Wer mit der `.msi` (Windows) oder der `.deb` (Linux) installiert hat, wird bei jedem Update nach
Administratorrechten gefragt, auch direkt nach dem Anmelden.

## Deinstallieren

- **Windows:** Einstellungen → Apps → „Superfuse Connector“ → Deinstallieren.
- **Mac:** Den Connector über das Symbol beenden und die App aus „Programme“ in den Papierkorb legen.
- **Linux:** Die `.AppImage` löschen bzw. das Paket `superfuse-connector` entfernen.

Die Einstellungen (Geräte, Adressen, Kopplung) bleiben im Konfigurationsordner des Benutzers erhalten.
