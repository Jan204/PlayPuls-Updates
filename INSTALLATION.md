# PlayPuls 1.0.0.5 einrichten

Windows 64-Bit (x64). [Anleitung und FAQ](https://play-puls.de/ls-tool)

Installer verwenden oder das Portable-ZIP vollständig entpacken und PlayPuls.exe öffnen. Zugehörige Unterordner müssen erhalten bleiben.

## Erste Schritte

### 1. Mit Discord anmelden

Oben in der App das Kontomenü öffnen und „Mit Discord anmelden“ wählen. Im Browser mit deinem eigenen Discord-Konto anmelden und die Freigabe für PlayPuls bestätigen. Danach zur App zurückkehren. Oben erscheint dein Name.

### 2. Community, Server und Bereich / Hof wählen

Unter Spielwelt → Server die gewünschte Community, den LS-Server und den Bereich / Hof auswählen. Fehlt die Auswahl, muss dir die Communityverwaltung den passenden Zugriff freigeben.

### 3. Spiel und Modordner vorbereiten

LS25 vollständig schließen. In Einstellungen das LS25-Profil und die Spielanwendung prüfen. Unter Tools → Modordner ein Ordnerprofil mit Name und Pfad anlegen oder auswählen und aktivieren. Die optionale Zuordnung bestimmt, zu welchem Server der Ordner gehört. Ohne Zuordnung bleibt der lokale Spielstart möglich. Beim gewählten Ordner „PlayPuls Mod herunterladen und einfügen“ wählen. Host und Mitspieler benötigen dieselbe Mod-ZIP.

Ein grüner Haken neben „PlayPuls-Mod“ zeigt den neuesten geprüften Modstand im gewählten Ordner. Ein gelbes Ausrufezeichen weist auf ein verfügbares Update hin.

Alternativ unter Einstellungen → Mod & Updates → „PlayPuls Mod speichern unter…“ die Mod an einem beliebigen Ort speichern und selbst in den Modordner kopieren. Beende LS25 vor dem Austausch vollständig und starte es danach neu. Ein erneutes Laden des Spielstands allein reicht nicht aus.

### 4. LS25 starten

Die PlayPuls-Mod für den gewünschten Spielstand aktivieren und den Spielstand laden. Für Online-Funktionen muss die App geöffnet bleiben. Offline kannst du die Mod ohne App verwenden.

### 5. Eigenen Verbindungscode anfordern

In der App Einstellungen → Mod & Updates → Mod-ID · Eigene Spielverbindung öffnen. Die Community und den Server prüfen; bei Bedarf über „Community / Server wählen…“ ändern. „Eigenen Code anfordern“ und anschließend „Kopieren“ wählen. Der Code ist fünf Minuten gültig und gehört zu deinem Konto. Nicht weitergeben.

### 6. Code in der Mod eingeben

Mit Strg+P das PlayPuls-HUD öffnen. Mit der mittleren Maustaste den Mauszeiger aktivieren. Im HUD „Einstellungen“ öffnen, den Code eingeben und „Discord verbinden“ wählen. Die bestätigte Verbindung abwarten.

Nutze für ein LS25-Profil immer nur eine laufende App. Beende eine zweite Installation oder die portable Ausgabe vollständig. Minimieren reicht nicht.

Discord-Anmeldung in der App und Spielverbindung per Code sind zwei getrennte Schritte. Die bestätigte Spielverbindung bleibt auf diesem PC gespeichert. Bei unveränderter und weiterhin berechtigter Zuordnung brauchst du nach einem normalen Neustart keinen neuen Code. Bei einer anderen Community, einem anderen Server oder Aufgabenbereich einen neuen Code anfordern und in der Mod eingeben. Ein neuer Code kann die alte Verbindung ersetzen. Ein Hofwechsel innerhalb desselben Aufgabenbereichs benötigt keinen neuen Code.


## Offline-Modus

Im Mod-HUD unter Einstellungen „Offline-Modus“ einschalten. Aufgaben und Handelsaufträge werden auf diesem PC je Spielstand und Spielhof gespeichert. Der Fuhrpark kommt direkt aus dem Spiel. App und Verbindungscode sind dafür nicht nötig. Spielstanddaten und lokale Planungen bleiben dabei auf diesem PC. Wenn die App läuft, kann der geöffnete ModHub-Reiter die öffentliche Liste auch ohne Discord-Anmeldung laden.

Für eine spätere Übertragung die App öffnen, das gewünschte Ziel prüfen und die Spielverbindung herstellen. Unter „Arbeitsplan & HUD“ kannst du die Übernahme von Offline-Aufgaben einstellen. Automatisch funktioniert sie nur bei eindeutiger Hofzuordnung. Handelsaufträge überträgst du manuell. Passende Ziele und Früchte müssen im Online-Bereich vorhanden sein. Erledigte Arbeitsschritte, Lieferungen und Geld werden nicht nachgebucht. Lokale Planungen werden nicht zwischen Mitspielern verteilt.


## Serververwaltung und Sync

Unter Tools → Serververwaltung einen Server mit Name, Adresse, zugeordnetem Modordner und Webinterface-Zugang anlegen. Die Anzeige und verfügbaren Aktionen richten sich nach den tatsächlich bestätigten Webinterface-Rechten. Das Administratorpasswort benötigt Game-Admin-Berechtigung.

HTTP bleibt nutzbar, überträgt Daten jedoch unverschlüsselt. Nutze HTTPS, wenn dein Webinterface es anbietet.

Über das Sync-Symbol den Abgleich einschalten oder fortsetzen. Bei laufendem LS25 wartet die Prüfung. Bei geschlossenem Spiel erscheint eine Vorschau, wenn Downloads, Versionskonflikte oder lokale Entfernungen anstehen. Ohne Änderungen wird Sync direkt aktiv. Nach einer Bestätigung prüft die App den Bestand erneut und führt den ersten Abgleich aus. Danach prüft die Automatik alle drei Minuten. Bei unterschiedlichen Versionen zeigt die App Dateiname und beide Versionsnummern. „Server übernehmen“ lädt die Server-Version. „Lokal behalten“ fragt zusätzlich, ob diese Version auch hochgeladen werden soll; ohne Zustimmung bleibt sie nur lokal. Die lokale Auswahl gilt bis sich eine Version ändert. Zusätzliche lokale Mod-ZIPs werden beim 1:1-Sync weiterhin entfernt. Andere Dateien und Unterordner bleiben bestehen. Sichere eigene Modänderungen vorher außerhalb dieses Ordners. Während LS25 läuft, wartet der automatische Download. Fehlgeschlagene Übertragungen erscheinen in einem Fehlerfenster; die Automatik pausiert bis zum Fortsetzen über Sync. Unklare Uploads zuerst im Webinterface prüfen.

Ein früher eingerichteter ergänzender Abgleich wird erst durch bewusstes Aus- und Wiedereinschalten von Sync auf 1:1 umgestellt. Manuelle Mod-Downloads bleiben ergänzend.


## Bedienung und Hilfe

- Strg+P: HUD ein- oder ausblenden.
- Mittlere Maustaste: Mausfunktion bei geöffnetem HUD ein- oder ausschalten.
- HUD-Kopfzeile ziehen: HUD verschieben.
- „Alle Anzeigen“: größere Übersicht zum gewählten Reiter öffnen.
- „Version 1.0.0.5“ unter Info & Hilfe: die Versionsübersicht öffnen.

Wenn Daten fehlen, zuerst Community, Server, Bereich / Hof und Rechte prüfen. Anschließend den Verbindungsstatus unter Einstellungen → Verbindung & Diagnose ansehen. Bei einem abgelaufenen Code einen neuen anfordern. „Verbindung trennen“ entfernt den lokalen Zugang auch dann, wenn eine Online-Abmeldung nicht bestätigt werden kann.

Im Offline-Modus werden keine Kontodaten aus der Webseite geladen. Eine leere Offline-Liste bedeutet nicht, dass Online-Aufgaben gelöscht wurden. Welche Aufgaben nach dem Wiederverbinden übernommen werden, stellst du unter „Arbeitsplan & HUD“ ein.

Ist das Spiel noch geöffnet, können Modinstallation, Ordnerwechsel und automatische Downloads warten. LS25 vollständig beenden und danach erneut versuchen.

Der Installer bietet „Versionsübersicht öffnen?“ als freiwillige Auswahl an. Unter der Kurzfassung kannst du „Vollständige Patchnotes“ aufklappen. Du findest die Übersichten auch unter Info & Hilfe → Version 1.0.0.5.

Unter Einstellungen → Darstellung kannst du eine vorgegebene oder eigene Akzentfarbe wählen und ein JPG-, PNG- oder WebP-Bild als Hintergrund verwenden. PlayPuls speichert Farbschema und Akzentfarbe sofort.

Weitere Anleitung und FAQ: https://play-puls.de/ls-tool
PlayPuls: https://play-puls.de
Game News, Guides uvm.: https://dein-gamepuls.de


## Programm aktualisieren

PlayPuls prüft beim Start und während des Betriebs auf Toolupdates. Mit „Updates prüfen“ lässt sich die Prüfung jederzeit anstoßen. Bei einem neuen Angebot „Herunterladen“ wählen, um den Download zu starten, oder mit „Später“ verschieben. Der Button „Update herunterladen“ in den Einstellungen öffnet die Abfrage erneut. Nach dem geprüften Download „Jetzt neu starten“ oder „Später neu starten“ wählen. Während LS25 läuft, ist die Installation gesperrt.

Wer schon einen Teststand mit derselben Versionsnummer nutzt, beendet PlayPuls und installiert das neue Setup manuell. Die automatische Updateprüfung bietet höhere Versionsnummern an. Beim Portable-Paket einen frisch entpackten Ordner verwenden. Host und Mitspieler benötigen dieselbe Mod-ZIP.

## Automatische Feldübertragung

Verwende die mitgelieferte PlayPuls-Mod 1.0.0.2. Nach der Spielverbindung zeigt die App bei einem neu erkannten selbst gehosteten Spielstand eine Freigabeabfrage für die Übertragung. „Nein“ pausiert die Spielstanddaten. Du kannst die Freigabe später unter Einstellungen → Mod & Updates → Spielstand-Sync erteilen.

Bei einer eingerichteten Dedicated-Feldquelle übernimmt die App die bestätigte Serverzeitzone und überträgt vollständige, frische Feldproben. Die Website zeigt Kartenbild und Feldumrisse an, wenn die passende Quelle diese Daten liefert.

Die Änderungen stehen in der lokalen Versionsübersicht unter Info & Hilfe → Version 1.0.0.5.

## PlayPuls Mod separat aktualisieren

Ab App 0.0.0.6 wird der signierte PlayPuls-Modkanal beim Start und anschließend alle sechs Stunden geprüft. Einstellungen → Mod & Updates → PlayPuls Mod prüfen beziehungsweise Modupdate herunterladen verwenden. Ein kompatibles Modupdate benötigt kein Toolupdate. Nach dem Download die Mod bei geschlossenem LS25 über die Ordnerverwaltung einfügen oder frei speichern. Host und Mitspieler brauchen dieselbe ZIP. Bei aktivem 1:1-Sync zuerst den Server aktualisieren, da dessen Stand sonst wieder lokal übernommen wird.

## Server-Mods

Der automatische Moddownload vergleicht zuerst Dateiname und Version. Nach „Starten“ oder „Stoppen“ läuft ein Countdown von drei Sekunden. Danach aktualisiert PlayPuls den Serverstatus und die Modangebote. „Mods Updaten“ ist verfügbar, sobald der Abruf einen gestoppten Server und verfügbare Modupdates bestätigt. Beim Ersetzen einer Mod zeigt das Tool den Fortschritt des neuen Uploads. Ein abgebrochener Austausch lässt sich über den Serverbestand im Webinterface prüfen.
