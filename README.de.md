# Yap: Offline-Diktiersoftware und lokale Transkription für Mac, Windows, iPhone und Android (DSGVO / § 203 StGB)

**Sprachen:** [English](README.md) · **Deutsch (DACH / DSGVO)** · [Português (Brasil & Portugal)](README.pt-BR.md)

Taste gedrückt halten, sprechen, loslassen: Yap tippt Ihren Text inklusive Satzzeichen direkt in das aktive Programm (Word, LibreOffice Writer, Praxissoftware, Kanzleisoftware, E-Mail, Browser, Terminal oder IDE). Auf Mac und Windows läuft die Spracherkennung vollständig lokal auf Ihrem Rechner (NVIDIA Parakeet TDT v3 und Whisper). Es werden keine Audiodaten hochgeladen, kein Cloud-LLM schreibt Texte um, und Diktate funktionieren auch im Flugmodus.

## Diktat ohne Internet testen

Wählen Sie [Yap für Mac](https://yapapp.cc/de/mac?utm_source=github&utm_medium=readme&utm_campaign=mac_offline_test&utm_content=release-de-mac) oder [Yap für Windows](https://yapapp.cc/de/windows?utm_source=github&utm_medium=readme&utm_campaign=windows_offline&utm_content=release-de-store). Unter Windows können Sie die signierte Version aus dem Microsoft Store installieren. Laden Sie das Sprachmodell beim ersten Start vollständig herunter.

Trennen Sie danach WLAN und Ethernet. Öffnen Sie eine leere Datei in TextEdit oder im Windows-Editor. Halten Sie auf dem Mac **Fn**, unter Windows **Strg + Windows** gedrückt. Sagen Sie „Der Termin ist am Freitag um neun Uhr“ und lassen Sie die Tasten los. Prüfen Sie den Text, bevor Sie die Verbindung wiederherstellen.

## Aufnahmen und Preise

- **Lokaler Audio-Transkribierer im Browser (erste 60 Min./Datei kostenlos):** [yapapp.cc/de/audio-to-text](https://yapapp.cc/de/audio-to-text?utm_source=github&utm_medium=readme&utm_campaign=de-dach-dec2026&utm_content=transcriber) (WAV, MP3, M4A, MP4; Export als `.docx`, `.txt`, `.srt`, `.vtt`; Sprechererkennung lokal im Tab).
- **Lokale Transkription für Praxen, Kanzleien und Teams:** [yapapp.cc/de/offline-transcription](https://yapapp.cc/de/offline-transcription?utm_source=github&utm_medium=readme&utm_campaign=de-dach-dec2026&utm_content=hub) (mit Anleitung zum Netzwerktest und Preisen in EUR oder CHF).
- **Einzel- und Team-Lizenzen (sofortige Stripe-Rechnung, EUR / CHF):**
  - **Einzelplatz Lifetime (Einmalzahlung, kein Abo):** 99 € bis 7. Januar 2027 (regulär 129 €; Schweiz CHF 84 / regulär CHF 109) über [yapapp.cc/de/pricing#prepaid](https://yapapp.cc/de/pricing?utm_source=github&utm_medium=readme&utm_campaign=de-dach-dec2026&utm_content=lifetime#prepaid)
  - **Jahresabo (10 Tage kostenlos testen):** 49 € im 1. Jahr, danach 69 €/Jahr (CHF 42 / CHF 59) oder 6,90 €/Monat; einmaliger Monats-Pass 9 €
  - **Team-Lifetime-Pakete (Einmalzahlung, übertragbare `YAP-XXXX`-Codes, 30 Tage Erstattung für ungenutzte Plätze):** 3 Plätze 267 € (CHF 225) · 5 Plätze 395 € (CHF 335) · 10 Plätze 690 € (CHF 580) über [yapapp.cc/de/teams#order](https://yapapp.cc/de/teams?utm_source=github&utm_medium=readme&utm_campaign=de-dach-dec2026&utm_content=teams#order)
  - **Team-Jahreslizenzen:** ab 55,20 €/Platz/Jahr (ab 3 Plätzen)

## Installation (Windows, macOS, Nextcloud, LibreOffice)

| Plattform | Installation |
|---|---|
| **Windows 10/11 (x64 & ARM64)** | `winget install OMegaEnterprise.Yap` · `scoop bucket add yap https://github.com/founden-bot/scoop-bucket && scoop install yap/yap` · `choco install yap` · [Microsoft Store](https://apps.microsoft.com/detail/9N43FGHT4TWP) |
| **macOS (Apple Silicon M1+)** | `brew tap founden-bot/tap && brew install --cask founden-bot/tap/yap` · [Mac App Store](https://apps.apple.com/app/id6817714973) · [Setapp](https://setapp.com/apps/yap) |
| **Nextcloud & LibreOffice (DACH)** | [Yap für Nextcloud (AGPL-3.0)](https://yapapp.cc/de/nextcloud?utm_source=github&utm_medium=readme&utm_campaign=de-dach-dec2026) · [Yap für LibreOffice Writer (MIT)](https://yapapp.cc/de/libreoffice?utm_source=github&utm_medium=readme&utm_campaign=de-dach-dec2026) |

## Für Berufe mit Schweigepflicht (§ 203 StGB / DSGVO Art. 9)

- **Ärzte & Praxen:** [yapapp.cc/de/doctors](https://yapapp.cc/de/doctors?utm_source=github&utm_medium=readme&utm_campaign=de-dach-dec2026) (inkl. nativer Philips-SpeechMike-Unterstützung und lokalem Fachwörterbuch)
- **Anwälte & Kanzleien:** [yapapp.cc/de/lawyers](https://yapapp.cc/de/lawyers?utm_source=github&utm_medium=readme&utm_campaign=de-dach-dec2026)
- **Praxis- und Kanzlei-Teams:** [yapapp.cc/de/teams](https://yapapp.cc/de/teams?utm_source=github&utm_medium=readme&utm_campaign=de-dach-dec2026)
- **IT- & Sicherheitsnachweis:** [yapapp.cc/security](https://yapapp.cc/security?utm_source=github&utm_medium=readme&utm_campaign=de-dach-dec2026) · [yapapp.cc/verify](https://yapapp.cc/verify?utm_source=github&utm_medium=readme&utm_campaign=de-dach-dec2026)
