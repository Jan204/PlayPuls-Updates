# VirusTotal-Prüfung für PlayPuls 1.0.0.5

Beide Analysen wurden am 24. Dezember 2026 abgeschlossen. Die SHA-256-Prüfsummen stimmen mit den geprüften Dateien überein.

| Datei | Meldungen | SHA-256 |
| --- | --- | --- |
| [PlayPuls-1.0.0.5-Setup.exe](https://www.virustotal.com/gui/file/13d43435c6e300a4dc9200eec5199a5a1d882078085fd53542a19a151f29f776) | 2 von 69 | 13d43435c6e300a4dc9200eec5199a5a1d882078085fd53542a19a151f29f776 |
| [PlayPuls.exe](https://www.virustotal.com/gui/file/5ad1493f4759f34deeeea796c83f1b642839820c28026aa0c3fc4c0b119513f0) | 4 von 70 | 5ad1493f4759f34deeeea796c83f1b642839820c28026aa0c3fc4c0b119513f0 |

| Datei | Anbieter | Meldung |
| --- | --- | --- |
| Setup | SecureAge | Malicious |
| Setup | Trapmine | Malicious.moderate.ml.score |
| Programmdatei | Arctic Wolf | Unsafe |
| Programmdatei | Microsoft | Trojan:Win32/Wacatac.B!ml |
| Programmdatei | SecureAge | Malicious |
| Programmdatei | Skyhigh (SWG) | BehavesLike.Win64.Backdoor.wc |

Bei beiden Dateien unterstützten Avast-Mobile, BitDefenderFalx, Symantec Mobile Insight und Trustlook den Dateityp nicht. ClamAV überschritt beim Setup das Zeitlimit.

Im Vergleich zum Bericht vom 13. Dezember für 1.0.0.4 kam bei der Programmdatei die Microsoft-Erkennung hinzu. Beim Setup kam SecureAge hinzu und Trapmine änderte die Einstufung von Suspicious.low.ml.score auf Malicious.moderate.ml.score. Die Ursachen sind ungeklärt. Ein Fehlalarm ist nicht bestätigt.

Die 1.648 Programmdateien im entpackten Setup stimmen mit dem portablen ZIP überein. Das ZIP wurde nicht separat bei VirusTotal eingereicht.
