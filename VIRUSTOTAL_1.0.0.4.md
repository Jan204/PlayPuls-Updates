# VirusTotal-Prüfung für PlayPuls 1.0.0.4

Die drei Virenscans vom 13. Dezember 2026 sind abgeschlossen. Die SHA-256-Werte der Berichte stimmen mit den lokalen Dateien überein. Die Programmdatei liegt sowohl im Installer als auch im portablen Paket.

| Datei | Meldungen | SHA-256 |
| --- | ---: | --- |
| [PlayPuls-1.0.0.4-Setup.exe](https://www.virustotal.com/gui/file/518efd15cbfe6b823ad7118801c011e351da188810bb7a14732d78280f42490e) | 1 von 68 | `518efd15cbfe6b823ad7118801c011e351da188810bb7a14732d78280f42490e` |
| [PlayPuls.exe](https://www.virustotal.com/gui/file/e4a698c50796a15eca1cade3cbd98f2cfa66e44fa7291bd1a96f959e97d40a3a) | 3 von 69 | `e4a698c50796a15eca1cade3cbd98f2cfa66e44fa7291bd1a96f959e97d40a3a` |
| [PlayPuls-1.0.0.4-Portable.zip](https://www.virustotal.com/gui/file/ee052507dd6d64a51be93850463706ec9d3b2c363ac27de2e3297331c435cc7d) | 0 von 64 | `ee052507dd6d64a51be93850463706ec9d3b2c363ac27de2e3297331c435cc7d` |

## Welche Meldungen sind bekannt?

| Datei | Anbieter | Meldung |
| --- | --- | --- |
| Setup | Trapmine | `Suspicious.low.ml.score` |
| Programmdatei | Arctic Wolf | `Unsafe` |
| Programmdatei | SecureAge | `Malicious` |
| Programmdatei | Skyhigh (SWG) | `BehavesLike.Win64.Backdoor.wc` |

Beim [vorherigen Paket von 1.0.0.4](https://github.com/Jan204/PlayPuls-Updates/blob/be9717e407c3143c8c2d2946f1c6345d5052ee2c/VIRUSTOTAL_1.0.0.4.md) meldeten dieselben vier Anbieter dieselben Fundnamen. Der Vergleich allein klärt den Verdacht nicht. Insbesondere lässt sich aus der Skyhigh-Meldung weder eine Hintertür noch ein Fehlalarm ableiten.

## Prüfungen ohne Ergebnis

- **Setup.** ClamAV überschritt das Zeitlimit. Avast-Mobile, BitDefenderFalx, Symantec Mobile Insight und Trustlook unterstützten den Dateityp nicht.
- **Programmdatei.** Avast-Mobile, BitDefenderFalx, Symantec Mobile Insight und Trustlook unterstützten den Dateityp nicht.
- **Portable ZIP.** Tamiza und ClamAV überschritten das Zeitlimit. Bei Trustlook scheiterte die Prüfung. Arctic Wolf, BitDefenderFalx, Palo Alto Networks, SecureAge, Symantec Mobile Insight und Trapmine unterstützten den Dateityp nicht.

VirusTotal wies beim Hochladen auf die Größenbegrenzung für Archive hin. Das Ergebnis gilt für die ZIP als Ganzes. Für die enthaltene Programmdatei gilt der separate EXE-Bericht. Alle 1.648 Programmdateien im entpackten Setup stimmen bytegenau mit den Dateien im ZIP überein.
