<div align="center">

<img src="docs/logo.png" alt="Hayate Logo" width="128">

# Hayate 疾風

**Zero Stutter. Full Power.**

Mehr FPS, weniger Input-Lag, keine Ruckler. Windows-Optimierung für Gamer, gemacht für Call of Duty, Counter-Strike 2 und alle anderen Spiele.

[![Download](https://img.shields.io/github/v/release/SynxVAL/fps-toolbox?label=Download&style=for-the-badge&color=22C55E)](https://github.com/SynxVAL/fps-toolbox/releases/latest)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0B0F19?style=for-the-badge&logo=windows)
[![PayPal](https://img.shields.io/badge/Vollversion-PayPal-2563EB?style=for-the-badge&logo=paypal)](https://www.paypal.com/paypalme/gordej)

</div>

---

<div align="center">
<img src="docs/hayate-start.gif" alt="Hayate Startanimation" width="420">
</div>

## Was ist Hayate?

Hayate (japanisch 疾風, „Sturmwind") ist ein Werkzeug, das einen Windows-PC Schritt für Schritt auf maximale Gaming-Leistung bringt. Es findet die Stellen, an denen dein PC FPS verschenkt oder Eingaben verzögert, behebt sie mit einem Klick und misst vorher und nachher, was es gebracht hat.

Jede Änderung wird vorher gesichert und lässt sich jederzeit mit einem Klick rückgängig machen.

## Funktionen

### Analyse und Messung
- **Systemcheck**: prüft RAM-Takt (XMP/EXPO), Bildwiederholrate, Energieplan, Treiber, Game Mode und vieles mehr. Grün = passt, Gelb = Hinweis, Rot = hier fehlt Leistung.
- **Benchmark**: misst FPS, 1%- und 0,1%-Lows, Stutter und Latenz mit PresentMon, auf Wunsch über drei Durchläufe gemittelt.
- **Vorher/Nachher-Bild**: erzeugt mit einem Klick ein Bild mit deinen Ergebnissen, zum Teilen auf Discord, Instagram oder TikTok.
- **Live-Monitor**: Temperatur, Takt, Auslastung und Throttling von CPU und Grafikkarte (NVIDIA und AMD).
- **Netzwerk & Ping**: Ping, Jitter, Paketverlust und Bufferbloat-Test.

### Optimierung
- **Gaming-Tweaks**: geprüfte Windows-Einstellungen für weniger Input-Lag, einzeln auswählbar und mit Sicherung.
- **Latenz & MSI-Modus**: MSI-Modus und Interrupt-Priorität für Grafikkarte, Netzwerk und USB, Latenz-Test (DPC/ISR) und Erkennung von Software, die Mikroruckler verursacht.
- **Gaming-Modus**: beendet störende Hintergrundprogramme beim Spielen und stellt danach alles wieder her, auf Wunsch automatisch beim Spielstart oder per **Strg+Alt+G**.
- **Spiel-Configs**: optimierte `autoexec.cfg` für CS2, Sicherung und beste Einstellungen für Call of Duty.
- **Bereinigung**: Temp-Dateien, Update-Cache und Shader-Caches (DirectX, NVIDIA, AMD, Intel).
- **Autostart und Energie**: unnötige Autostarts abschalten, passender Energieplan.
- **Ryzen X3D**: legt Spiele automatisch auf die V-Cache-Kerne.

### Für Fortgeschrittene
- **Checkliste BIOS & Treiber**: alles, was von Hand im BIOS oder Treiber eingestellt werden muss, mit automatischer Erkennung des aktuellen Stands.
- **Tuning-Assistent**: Startwerte für Curve Optimizer, Undervolting und RAM-Tuning passend zur erkannten Hardware.
- **Treiber neu (DDU)**: geführte, saubere Neuinstallation des Grafiktreibers.
- **OBS für Streamer**: passende Encoder-Einstellungen für deine Grafikkarte.
- **Updates**: zeigt BIOS-, Grafik- und Chipsatztreiber mit Alter und Download-Link.

### Komfort
- Heller und dunkler Modus, Deutsch und Englisch
- Suchfeld für alle Bereiche (**Strg+F**)
- Automatische Updates direkt aus der App
- Alles zurücksetzen mit einem Klick
- Portabler Betrieb vom USB-Stick möglich

## Download und Start

1. Unter **[Releases](https://github.com/SynxVAL/fps-toolbox/releases/latest)** die neueste ZIP-Datei herunterladen.
2. Entpacken und **Hayate.exe** starten. Eine Installation ist nicht nötig.
3. Die Abfrage nach Administratorrechten bestätigen. Hayate braucht sie, um Windows-Einstellungen zu ändern.

> **Windows-SmartScreen-Warnung?** Hayate ist (noch) nicht digital signiert. Klicke auf **„Weitere Informationen" → „Trotzdem ausführen"**.

**Voraussetzungen:** Windows 10 oder 11 (64 Bit). Sonst nichts, alles Nötige ist in der EXE enthalten.

## Demo und Vollversion

| | Demo | Vollversion |
|---|:---:|:---:|
| Systemcheck, Benchmark, Live-Monitor, Netzwerk-Test | ✔ | ✔ |
| Vorher/Nachher-Bild, Vorabcheck | ✔ | ✔ |
| Tweaks, MSI-Modus, Bereinigung, Gaming-Modus anwenden | – | ✔ |
| Spiel-Configs schreiben | – | ✔ |
| PDF-Bericht mit Vorher/Nachher-Diagramm | – | ✔ |

**Vollversion kaufen:** In Hayate oben rechts auf **„Demo-Version"** klicken, dann auf **„Vollversion kaufen (PayPal)"**. Bei der Zahlung die angezeigte **Machine-ID** als Notiz angeben. Den Lizenzschlüssel bekommst du anschließend per Nachricht.


## PC optimieren lassen

Lieber alles von einem Profi erledigen lassen, inklusive BIOS, Treiber, Übertakten und Vorher/Nachher-Bericht?

1. Hayate starten und im **Systemcheck** auf **„Vorabcheck für Techniker speichern"** klicken.
2. Die Datei vom Desktop an mich schicken.
3. Du bekommst eine Einschätzung, was bei deinem PC drin ist, und ein Angebot (Basic, Pro oder Ultimate).

## Sicherheit

- Vor jeder Änderung legt Hayate eine **Sicherung** an und auf Wunsch einen **Windows-Wiederherstellungspunkt**.
- **„Alles zurücksetzen"** stellt Tweaks, Dienste, Autostart und Energieplan auf den Ursprungszustand zurück.
- Der **Tweak-Wächter** erkennt, wenn ein Windows-Update Einstellungen zurücksetzt.
- Es werden keine Daten an Dritte gesendet. Online geht Hayate nur für die Update-Prüfung (GitHub), den Netzwerk-Test und den PresentMon-Download.

Daten und Sicherungen liegen unter `C:\ProgramData\Hayate`. Der Ort lässt sich im Tab **Updates → „Speicherort ändern"** auf ein anderes Laufwerk verlegen.

## Häufige Fragen

**Bringt das wirklich mehr FPS?**
Das hängt vom PC ab. Am meisten bringen meist falsche Grundeinstellungen wie RAM ohne XMP/EXPO, 60 Hz statt 144 Hz oder ein falscher Energieplan, dazu Hintergrundsoftware. Der Benchmark zeigt dir schwarz auf weiß, was sich verändert hat.

**Kann ich dafür gebannt werden?**
Nein. Hayate ändert nur Windows- und Treiber-Einstellungen sowie offizielle Config-Dateien und greift nicht in laufende Spiele ein.

**Wie mache ich alles rückgängig?**
Im Tab **Gaming-Tweaks** auf **„Alles zurücksetzen"** klicken.

## Hinweis

Übertakten, Undervolting und BIOS-Änderungen erfolgen auf eigenes Risiko und können die Garantie berühren. Hayate ändert daran nichts automatisch, sondern zeigt nur Startwerte und Vorgehen. Die Software wird ohne Gewähr bereitgestellt.

---

<div align="center">

Made with ⚡ by **Synx** · © 2026 · Alle Rechte vorbehalten

</div>
