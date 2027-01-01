<div align="center">

# Phishing Defender

**Ein Lernspiel, das Kindern zeigt, wie man gefälschte E-Mails erkennt.**

[![Download](https://img.shields.io/badge/download-Windows%20%C2%B7%20Mac%20%C2%B7%20Linux-ffc845?labelColor=2a2d33)](https://github.com/yusef03/PhishingDefender/releases/latest)
[![Java](https://img.shields.io/badge/Java-17-454a53?labelColor=2a2d33)](https://adoptium.net)

[Spielen](#spielen) · [Steuerung](#steuerung) · [Technik](#technik) · [Projektseite](https://yusefbach.de/projekte/phishing-defender/)

<img src="docs/bilder/spiel.webp" alt="Spielszene: Eine verdächtige E-Mail, Punktestand, Zeitleiste und ein Hinweis" width="860">

</div>

## Worum es geht

Du bist Cyber-Detektiv und bekommst E-Mails. Sind sie echt oder Phishing? Die Zeit läuft, und jede falsche Entscheidung kostet ein Leben. Ein Scan gibt Hinweise, kostet aber Zeit.

| | |
| --- | --- |
| **Zielgruppe** | Kinder und Jugendliche von 8 bis 14 Jahren |
| **Level** | Drei Schwierigkeitsstufen, drei Leben, Bonus nach fünf richtigen Antworten |
| **Motivation** | Sterne, Highscores und Erfolge |
| **Hinweise** | Ein Scan zeigt, worauf man bei der Mail achten sollte |

## Spielen

1. [Neueste Version herunterladen](https://github.com/yusef03/PhishingDefender/releases/latest): `PhishingDefender.exe` für Windows, `PhishingDefender.jar` für Mac und Linux.
2. [Java 17](https://adoptium.net) oder neuer installieren, falls es noch fehlt.
3. Datei per Doppelklick starten, oder im Terminal:

```bash
java -jar PhishingDefender.jar
```

Eine kleine Version läuft auch [direkt im Browser](https://yusefbach.de/projekte/phishing-defender/).

## Steuerung

| Taste | Aktion |
| --- | --- |
| `A` | E-Mail ist sicher |
| `L` | E-Mail ist Phishing |
| `Leertaste` | Pause |
| `Esc` | Zurück zur Level-Auswahl |

## Technik

- **Java 17 und Swing, ohne Game-Engine.** Scrollen, Animationen und Schaltflächen sind eigene Bausteine auf Basis von `Graphics2D`.
- **Klare Trennung.** Daten, Logik und Oberfläche liegen in getrennten Paketen.
- **Inhalte als Daten.** Die E-Mails kommen aus einer JSON-Datei und lassen sich ohne Programmieren erweitern.
- **Flüssige Oberfläche.** Dateien und Töne laden im Hintergrund.

Was sich wann geändert hat, steht im [Changelog](CHANGELOG.md).

## Über das Projekt

Entstanden 2025 im dritten Semester meines Informatikstudiums an der Hochschule Hannover, allein geplant und umgesetzt, bewertet mit 1,0.

© Yusef Bach · [yusefbach.de](https://yusefbach.de) · [LinkedIn](https://www.linkedin.com/in/yusef-bach)
