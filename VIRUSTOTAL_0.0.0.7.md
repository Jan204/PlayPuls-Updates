# PlayPuls 0.0.0.7 – VirusTotal und Einordnung

## Aktueller Release-Kandidat vom 07.11.2026

Installer und enthaltene `PlayPuls.exe` wurden separat geprüft. Die lokal
berechneten SHA-256-Werte stimmen mit beiden abgeschlossenen Berichten
überein. Die Uhrzeiten entsprechen „Last Analysis Date“ in MEZ.

[VirusTotal-Prüfbericht für PlayPuls 0.0.0.7 – Installer](https://www.virustotal.com/gui/file/d8617d5f7f0df0b9a88f732b664b0c35fcbe0fc51a7813c648fe1709c6e64d5c) – 1 von 67 Engines meldet einen Verdacht.

[VirusTotal-Prüfbericht für PlayPuls 0.0.0.7 – Programmdatei](https://www.virustotal.com/gui/file/abbe0f70d961698d4ab1a0f4fa1a5b49e6f4dcc408a0d8d9bf4fe5965c7b3fa1) – 3 von 70 Engines melden einen Verdacht.

| Datei | Analysezeit (MEZ) | SHA-256 |
| --- | --- | --- |
| PlayPuls-0.0.0.7-Setup.exe | 19:27:40 | `d8617d5f7f0df0b9a88f732b664b0c35fcbe0fc51a7813c648fe1709c6e64d5c` |
| Enthaltene PlayPuls.exe | 19:27:31 | `abbe0f70d961698d4ab1a0f4fa1a5b49e6f4dcc408a0d8d9bf4fe5965c7b3fa1` |

- **Installer.** Trapmine meldet `Suspicious.low.ml.score`. ClamAV und
  TEHTRIS meldeten einen Timeout. Google und Skyhigh (SWG) sind als
  fehlgeschlagen markiert.
- **Programmdatei.** Arctic Wolf meldet `Unsafe`, SecureAge `Malicious`
  und Skyhigh (SWG) `BehavesLike.Win64.Backdoor.wc`. Google meldete
  einen Timeout.
- **Beide Dateien.** Avast-Mobile, BitDefenderFalx, Symantec Mobile Insight
  und Trustlook konnten den Dateityp nicht verarbeiten.

Trapmine, Arctic Wolf und SecureAge verwenden dieselben Fundnamen wie beim
Build vom 04.11.2026. Der Skyhigh-Fund hat jetzt die Endung `.wc` statt `.vc`.
Microsoft meldet bei der aktuellen EXE „Undetected“. Die Bündelung mit
PyInstaller und NSIS kommt als Erklärung für heuristische Meldungen infrage.
Eine Herstellerbestätigung als Fehlalarm steht aus. Der lokale VM-Befund
gehört zum älteren Build. Jan hat die dokumentierten Meldungen am 07.11.2026
für genau diese beiden Datei-Hashes akzeptiert. Die Veröffentlichungsfreigabe
steht separat aus.

## Historischer Testbuild vom 04.11.2026

Prüfstand 07.11.2026 (Europe/Berlin). Die Berichte gelten für den Testbuild vom 04.11.2026 mit den angegebenen SHA-256-Prüfsummen.
Installer und enthaltene `PlayPuls.exe` wurden separat geprüft.

[VirusTotal-Prüfbericht für PlayPuls 0.0.0.7 – Installer](https://www.virustotal.com/gui/file/af843c7ef2620312e7cf9b5b6033ceb62b2168bea7e3eab4f4ac17862c7488d8) – 1 von 68 Engines meldet einen Verdacht.

[VirusTotal-Prüfbericht für PlayPuls 0.0.0.7 – Programmdatei](https://www.virustotal.com/gui/file/0a0e5604a0a1671ad4c5e90314b1f01edc169585be1eb70506c8a79793757ce1) – 4 von 71 Engines melden einen Verdacht.

| Datei | Analysezeit | SHA-256 |
| --- | --- | --- |
| PlayPuls-0.0.0.7-Setup.exe | 15:47:57 | `af843c7ef2620312e7cf9b5b6033ceb62b2168bea7e3eab4f4ac17862c7488d8` |
| PlayPuls.exe | 15:48:40 | `0a0e5604a0a1671ad4c5e90314b1f01edc169585be1eb70506c8a79793757ce1` |

## Fundnamen und offene Engine-Prüfungen

- **Installer:** Trapmine meldet `Suspicious.low.ml.score`. ClamAV und
  TEHTRIS meldeten einen Timeout. Die Prüfung von Google war als fehlgeschlagen
  markiert.
- **Programmdatei:** Arctic Wolf meldet `Unsafe`, Microsoft
  `Program:Win32/Wacapew.C!ml`, SecureAge `Malicious` und Skyhigh
  (SWG) `BehavesLike.Win64.Backdoor.vc`.
- **Beide Dateien:** Avast-Mobile, BitDefenderFalx, Symantec Mobile Insight und
  Trustlook konnten den Dateityp nicht verarbeiten.

## Vergleich mit 0.0.0.6

Trapmine meldete beim damaligen Installer denselben Fund. Bei der EXE sind
die Meldungen von Arctic Wolf, SecureAge und Skyhigh identisch. Microsoft
meldete damals `Trojan:Win32/Wacatac.C!ml` und bei diesem Build
`Program:Win32/Wacapew.C!ml`. [Bisherige Einordnung und Datenzugriffe](VIRUSTOTAL_0.0.0.6.md)

Die Bündelung mit PyInstaller und NSIS ist eine mögliche Erklärung für heuristische Treffer. Eine Herstellerbestätigung als Fehlalarm liegt für diese Dateien nicht vor.

Die obigen Treffer und der damalige VM-Test gelten für diesen älteren Build.
Für die Freigabe sind die Berichte zu den aktuellen Datei-Hashes maßgeblich.
