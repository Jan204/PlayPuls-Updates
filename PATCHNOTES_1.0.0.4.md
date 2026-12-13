# PlayPuls 1.0.0.4

Windows x64 · LS25-Mod 1.0.0.2

Ihr könnt eine Aufgabe direkt im HUD anheften, den Traktor für die nächste Fahrt reservieren und bei einem Handelsauftrag im minimierten HUD sehen, wie viel ihr schon geliefert habt. Auf dem PC zeigt die Hofkarte, zu welchen Feldern bereits Aufgaben vorliegen.

## Windows-Tool

- **Geprüfte Lösungen.** Für neue Einreichungen erzeugt PlayPuls ein Erkennungsmerkmal aus der Meldung. Nach Freigabe steht die Lösung auch anderen Nutzern mit der aktualisierten App zur Verfügung. Hinweise zu TrackIR und zum belegten Port werden getrennt zugeordnet. Die Kategorie „Sonstiges“ allein löst keinen Treffer aus.
- **Lösungskatalog.** Beim ersten Scan ohne Internet nutzt PlayPuls die zuletzt gespeicherten Lösungen. Ein verspäteter Abruf kann einen neueren manuellen Abgleich nicht mehr ersetzen. Unter **Logs → Logdatei → Fehleranalyse** zeigt die Liste, wie viele Gruppen eine geprüfte Lösung haben.
- **Google-Suche.** Im Rechtsklickmenü könnt ihr vor der Suche den bereinigten Meldungstext prüfen, ändern oder selbst Suchbegriffe eingeben. Erst nach Bestätigung öffnet sich Google.
- **Höfe → Karte.** Die Karte zeigt Feldgrenzen, Kulturen, Wachstum und passende Aufgaben. Eine gelbe Markierung weist auf Aufgaben hin. Die Ansicht nutzt lokal gespeicherte Kartendaten und bereits geladene Aufträge. Nach Spielende seht ihr den letzten gespeicherten Stand mit Zeitangabe. Fehlt das Kartenbild, bleiben die Feldumrisse sichtbar.
- **Spielstart & Profile.** Legt für eure Spielumgebungen eigene Profile an, wählt ein Standardprofil und ordnet die Modordner zu. Profile lassen sich importieren und exportieren. Wechselt das aktive Profil bei beendetem LS25.
- **Änderungsverlauf.** Unter „Einstellungen“ könnt ihr Änderungen an Mods, Servern, Aufgaben, Handel, Profilen, Einstellungen und Updates nachverfolgen. Ein Doppelklick öffnet die Details mit Zeitpunkt, Quelle und den erfassten Werten vor und nach der Änderung. Für Servereinträge gelten eure Leserechte. Lokale Einträge bleiben auf dem PC.
- **Sitzungs-History.** Unter „Tools“ seht ihr Spielstarts und einzelne Besuche. Ein erneuter Beitritt während desselben Spielstarts lässt sich vom ersten Besuch unterscheiden. Kurze Ladephasen ohne Hof erzeugen keinen zusätzlichen Besuch.
- **Logs → Synchronisation.** Status und Verlauf zeigen den letzten Versuch, Bestätigungen, Übertragungsdauer, Datenmenge und Fehler. Die Auswertung vergleicht Zeiträume von 24 Stunden, sieben oder 30 Tagen. Beim Leeren des lokalen Verlaufs bleiben ausstehende Übertragungen und Serverdaten erhalten.
- **Sortierbare Tabellen.** Logdatei, Fehleranalyse und Synchronisation zeigen zuerst die neuesten Einträge. Ein Klick auf eine Spaltenüberschrift sortiert die Tabelle. Der nächste Klick kehrt die Reihenfolge um. Bei der Logdatei gilt die Sortierung für alle gefilterten Seiten.
- **Fehleranalyse.** Wiederholte LS25-Fehler werden gruppiert. Ihr seht Häufigkeit, betroffene Mod oder Datei sowie vorhandene Lösungsvorschläge. Die ursprüngliche Logstelle lässt sich direkt öffnen. Einzelne Funde könnt ihr bis zum nächsten Spielstart, bis zum Modupdate oder dauerhaft ausblenden.
- **Hilfe.** Die Suche führt zu den passenden Hilfethemen. Aus der Synchronisationsübersicht gelangt ihr direkt zur Erklärung der Messwerte und Diagrammfarben.

## Meldungen, Darstellung und Verbindung

- Unter **Einstellungen → Meldungen** bestimmt ihr für 13 Ereignisarten, ob die Meldung auf dem Desktop, im Spiel, an beiden Orten oder gar nicht erscheint. Meldewege und Ruhezeiten lassen sich je Spielprofil festlegen.
- Über die Glocke könnt ihr eine einzelne Meldung als gelesen markieren. Die Liste bleibt geöffnet. Der kurze Benachrichtigungston lässt sich für alle Spielprofile abschalten.
- PlayPuls speichert Farbschema und Akzentfarbe sofort. Aufgaben- und Handelsformulare verwenden dieselben Reiter wie die übrigen Ansichten. Bei wenig Platz rücken die Beschriftungen zusammen.
- Wenn PlayPuls beim Spielstart minimiert wird, verschwindet das Hauptfenster aus der Taskleiste. Das Programm läuft im Infobereich weiter.
- Öffnet sich bei der Discord-Anmeldung kein Browser, könnt ihr den Anmeldelink kopieren oder das Öffnen erneut versuchen.
- Pro LS25-Profil beantwortet nur eine laufende PlayPuls-Instanz die Spielanfragen. Damit verhindert die App, dass eine zweite Instanz die Aufgabenliste abwechselnd füllt und leert. Verbindungsprobleme werden getrennt von fehlenden Schreibrechten angezeigt.

## Arbeitsplan und HUD im LS25

- **Arbeitsplan, Favoriten und Hofteam** sind im PlayPuls-Menü unter „Alle anzeigen“ zu finden. Der Arbeitsplan ordnet Aufgaben nach Dringlichkeit und Bereich. So könnt ihr vor der nächsten Fahrt etwa die Feldarbeiten für den aktuellen Spielmonat durchsehen.
- **Nadel und Stern haben unterschiedliche Aufgaben.** Ein Rechtsklick auf einen Eintrag im HUD heftet ihn an. Angeheftete Einträge bleiben beim Minimieren sichtbar, auch wenn ihr den Reiter wechselt. Der Stern speichert einen Favoriten für später. Löst ihr die Nadel, bleibt der Favorit erhalten.
- **Reihenfolge ändern.** Zieht einen Eintrag im minimierten HUD oder in der Favoritenliste an die gewünschte Stelle.
- **Handel im kleinen HUD.** Neben dem Titel seht ihr das Symbol, die Ware und die bereits gelieferte Menge im Verhältnis zur Bestellmenge, zum Beispiel „Rote Bete · 125.000 / 500.000 Liter“.
- **Persönliches HUD.** Im Tool unter „Arbeitsplan & HUD“ könnt ihr Zeilenzahl, Größe, Deckkraft und Schnellaktionen anpassen. Ein Layout kann für alle Spiele, für einen Server mit Spielstand oder für ein Spielprofil gelten.
- **Navigation.** Wählt ein Feld oder ein festes Ziel. Richtungspfeil, Entfernung und Markierung lassen sich einzeln einstellen. Auf Wunsch verschwindet das Ziel bei der Ankunft.
- **Schnellaufgaben und Fortschritt.** Vorlagen erleichtern wiederkehrende Arbeiten. Ihr könnt den Fortschritt einsehen und korrigieren. Einzelne Messpunkte auf einem Feld reichen für einen automatischen Abschluss nicht aus.
- **Offline planen.** Bei der Rückkehr zur Online-Verbindung könnt ihr auswählen, welche lokalen Aufgaben übernommen werden. Eine automatische Übernahme setzt eine eindeutige Hofzuordnung voraus. Handelsaufträge übertragt ihr manuell. Lieferungen und Geld werden dabei nicht nachgebucht.

## Fuhrpark, Hofteam und Handel

- **Fahrzeug reservieren.** Im Fuhrpark könnt ihr direkt im HUD „Reservieren“ wählen. HUD und Übersicht zeigen, ob ein Fahrzeug frei, in Benutzung oder reserviert ist. Mietfahrzeuge tragen eine zusätzliche Kennzeichnung. Eine Reservierung ist eine Absprache im Team. Andere Fahrer können weiterhin einsteigen. Beim Abmelden wird die Reservierung aufgehoben.
- **Abfahrer rufen.** Gebt an, wo ihr Unterstützung braucht und wie viele Plätze frei sind. Fahrer können sich melden und ihre Ankunft bestätigen.
- **Aufgaben übergeben.** Schlagt einem anderen Fahrer eine Aufgabe mit einer Nachricht vor. Die Zuständigkeit wechselt erst, wenn der Empfänger annimmt. Eine Übergabe lässt sich auch ablehnen oder zurückziehen.
- **Feldnotizen.** Haltet Hinweise zu einem Feld privat fest oder teilt sie mit eurem Hof. Ihr könnt einen Bezug zu einer Aufgabe und eine Gültigkeitsdauer festlegen.
- **Teillieferungen.** Reserviert einen Teil der offenen Menge für eure Fahrt. Die Handelsansicht zeigt die gelieferten und noch offenen Mengen. Prüft die Lieferung am Ziel und erfasst sie manuell, wenn kein eindeutiger Liefernachweis vorliegt.

## Korrekturen im Spiel

- Mehrzeilige Handelsbeschreibungen haben eine eigene Vorschau. Mengen erscheinen ohne überflüssige Nachkommastellen.
- Das Kultursymbol steht in den Grundstücksdetails direkt hinter „Kultur“. Arbeitsplan, Favoriten und Hofteam haben eigene Menüsymbole.
- Hinweise unter der Aufgabenliste haben eine eigene Zeile. Im kleinen HUD sind Verbindungs- und Offline-Hinweise kürzer. Die Navigation verwendet Zeichen, die LS25 darstellen kann.
- Das Hofteam lässt sich auch bei fehlender Hofzuordnung öffnen. Ihr seht die Zuständigkeiten der geladenen Aufgaben und könnt die Zuordnung prüfen.
- Meldungen zu Aufgaben, Handel und ModHub werden beim nächsten Datenabgleich auf Wiederholungen geprüft. Zwei verschiedene Aufträge mit demselben Titel bleiben getrennte Ereignisse.

## Hofverwaltung im Web und Zusammenspiel mit Discord

Für diese Funktionen müssen die entsprechenden Dienste auf eurem Server eingerichtet sein. Welche Daten und Aktionen ihr seht, hängt von eurer Community, eurer Hofzuordnung und euren Rechten ab.

- **Hofchronik und Feldhistorie.** In der Chronik könnt ihr Vorgänge nach Hof und Zeitraum filtern. Die Feldhistorie unterscheidet beobachtete Feldzustände, erfasste Arbeiten und Korrekturen.
- **Saisonplaner.** Verschiebt Arbeiten über den Jahreswechsel hinweg. Die Vorschau zeigt vor dem Speichern, welche Termine und Erinnerungen sich ändern.
- **Vorlagen.** Plant mehrere Arbeitsschritte für mehrere Felder und prüft vor der Übernahme, wer zuständig ist.
- **Maschinenplanung.** Die Zeitplanung weist auf Überschneidungen hin und unterscheidet Spielzeit und Ortszeit. Damit könnt ihr die nächste Schicht planen, während die Reservierung im HUD für die laufende Sitzung gilt.
- **Lager und Hofstatistik.** Vergleicht Bestände, Zu- und Abgänge, Umlagerungen und Korrekturen. In der Statistik könnt ihr erfasste Leistungen und Teilmengen nach Zeitraum auswerten. Vollständige Tagesberichte setzen ausreichende Bestands- und Bewegungsdaten voraus.
- **Schwarzes Brett.** Teilt Hinweise mit dem Hof und prüft Lesebestätigungen und Zustellstatus. Die mobile Hofansicht bündelt die wichtigsten Bereiche in fünf Reitern.
- **Handlungsbedarf.** Legt fest, ob ein erreichter Grenzwert einen Hinweis, einen Vorschlag oder eine Aufgabe auslösen soll.
- **Schichtübergabe.** Haltet für die nächste Schicht fest, was noch ansteht. Die Zustellung an Discord setzt einen eingerichteten Kanal und passende Leserechte voraus. Ein kurzer Verbindungsabbruch gilt noch nicht als Schichtende.

## Hinweise zum Update

- Beendet PlayPuls und LS25 vollständig. Installiert das Setup oder entpackt die portable Ausgabe vollständig. Verwendet für dieselbe Spielumgebung nur eine laufende App.
- Aktualisiert die Mod im richtigen Modordner. Auf einem Multiplayer-Server brauchen der Host und alle Mitspieler dieselbe ZIP. Bei aktiviertem 1:1-Abgleich aktualisiert ihr zuerst den gestoppten Server. **Nach jedem Modwechsel LS25 vollständig neu starten.**
- Bei unveränderter, gültiger Spielverbindung braucht ihr nach dem Update keinen neuen Code. Prüft bei Problemen zuerst die laufende App, das Spielprofil und die gewählte Community mit Server und Bereich. Ein neuer Einmalcode kann die bisherige Kopplung ersetzen.
- Automatische Buchungen für Lieferungen, Ernte oder Aussaat benötigen eindeutige Spieldaten. Ein veränderter Füllstand oder ein anderer Feldzustand allein reicht dafür nicht aus.
