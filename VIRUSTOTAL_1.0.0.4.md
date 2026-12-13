# VirusTotal-Prüfung für PlayPuls 1.0.0.4

Die drei Virenscans vom 13. Dezember 2026 sind abgeschlossen. Die SHA-256-Werte der Berichte stimmen mit den lokalen Dateien überein. Die Programmdatei liegt sowohl im Installer als auch im portablen Paket.

| Datei | Meldungen | SHA-256 |
| --- | ---: | --- |
| [PlayPuls-1.0.0.4-Setup.exe](https://www.virustotal.com/gui/file/8f2ef4532de1d744896b7eb158ee2769e416fc964afa04648e8e38a8c31be555) | 1 von 63 | `8f2ef4532de1d744896b7eb158ee2769e416fc964afa04648e8e38a8c31be555` |
| [PlayPuls.exe](https://www.virustotal.com/gui/file/82ca8767607b47489972249f36ba5ec09b1ebb59fa94f4fad7075de64a189cba) | 3 von 69 | `82ca8767607b47489972249f36ba5ec09b1ebb59fa94f4fad7075de64a189cba` |
| [PlayPuls-1.0.0.4-Portable.zip](https://www.virustotal.com/gui/file/eb772c3162c7ebbf9cb915916c7cbc1f6a336567b18500f6ca670888ebc455d9) | 0 von 64 | `eb772c3162c7ebbf9cb915916c7cbc1f6a336567b18500f6ca670888ebc455d9` |

## Welche Meldungen sind bekannt?

| Datei | Anbieter | Meldung |
| --- | --- | --- |
| Setup | Trapmine | `Suspicious.low.ml.score` |
| Programmdatei | Arctic Wolf | `Unsafe` |
| Programmdatei | SecureAge | `Malicious` |
| Programmdatei | Skyhigh (SWG) | `BehavesLike.Win64.Backdoor.wc` |

Alle vier Anbieter meldeten bei [Version 1.0.0.2](https://github.com/Jan204/PlayPuls-Updates/blob/main/VIRUSTOTAL_1.0.0.2.md) dieselben Fundnamen. Beim korrigierten Paket von [Version 1.0.0.3](https://github.com/Jan204/PlayPuls-Updates/blob/main/VIRUSTOTAL_1.0.0.3.md) meldeten Trapmine, Arctic Wolf und SecureAge dieselben Verdachtsfälle. Bei Skyhigh lief damals die Zeit für die Prüfung der EXE ab.

Die Übereinstimmung mit früheren Meldungen belegt keinen Fehlalarm. Die Einstufung von Skyhigh allein belegt auch keine Hintertür. Für die aktuelle Programmdatei ist der Verdacht offen.

## Prüfungen ohne Ergebnis

- **Setup.** ClamAV überschritt das Zeitlimit. Bei Avast, AVG, Rising, Skyhigh (SWG) und Trellix ENS scheiterte die Prüfung. Avast-Mobile, BitDefenderFalx, Symantec Mobile Insight und Trustlook unterstützten den Dateityp nicht.
- **Programmdatei.** Avast-Mobile, BitDefenderFalx, Symantec Mobile Insight und Trustlook unterstützten den Dateityp nicht.
- **Portable ZIP.** ClamAV und Skyhigh (SWG) überschritten das Zeitlimit. Bei Trustlook scheiterte die Prüfung. Arctic Wolf, BitDefenderFalx, Palo Alto Networks, SecureAge, Symantec Mobile Insight und Trapmine unterstützten den Dateityp nicht.

Beim Hochladen wies VirusTotal auf die Größenbegrenzung für Archive hin. Das Ergebnis der ZIP gilt für das Archiv als Ganzes. Keiner der drei Anbieter, die die EXE beanstandeten, lieferte für die ZIP ein Ergebnis. Der separate Bericht zur Programmdatei bleibt deshalb wichtig.
