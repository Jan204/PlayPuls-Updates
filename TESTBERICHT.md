# PlayPuls 0.0.0.7 – Prüfstand zur Release-Vorbereitung

App und Setup 0.0.0.7, mitgelieferte Mod unverändert 0.0.0.5. Noch nicht veröffentlicht.

Jan bestätigte am 02.11.2026 den erfolgreichen Test des korrigierten automatischen Modabgleichs: „ok geht. danke“.

- Letzter vollständiger Prüflauf: 1.094 bestanden, ein Fehler beim lokalen Tcl/Tk-Teststart. Die zehn Acceptance-Tests bestanden separat; die Ursache des Startfehlers bleibt offen.
- Zwölf Layoutprüfungen bei vier Fenstergrößen bestanden. Weitere DPI-Skalierungen wurden nicht separat abgenommen.
- Geprüfter Programmstand: Prüfsummen, isolierte Installation, gepackter Start und isolierte Deinstallation bestanden. Release-Verpackung mit den aktualisierten Texten erneut geprüft: isolierte Installation, gepackter Start und Deinstallation erfolgreich; Programmdatei bytegleich mit dem getesteten Stand. 17 Paketbau-/Updatevertragsprüfungen bestanden.
- Native Modupdates und gemischte Uploads wurden isoliert geprüft. Eine vollständige eigene Prüfung am echten Server wird nicht behauptet.
- VirusTotal für die finalen Release-Dateien steht aus. Kein Release, kein Merge und keine Umstellung der aktiven Updatekanäle.

[Patchnotes](PATCHNOTES_0.0.0.7.md) · [Installation](INSTALLATION.md) · [Scanstatus](VIRUSTOTAL_0.0.0.7.md)

Jan hat die Veröffentlichung ausdrücklich zurückgestellt: möglicherweise folgt noch ein Modupdate. Aktuelle Pakete und Signaturen sind vorläufig. Nach einem Modupdate Paketinhalt, Kompatibilität, signierte Informationen, Prüfsummen und betroffene Prüfungen erneuern.
