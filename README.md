# 🔊 Sound-Aufbereitung für RC-Soundmodule

Browser-Tool, das beliebige Sounddateien in fertige WAV-Dateien für RC-Soundmodule umwandelt: Mono, 16 Bit, passende Abtastrate, gefiltert, gekürzt und mit sauberen Dateinamen.

**👉 Direkt starten:** https://ziege-one.github.io/RC-Sound-Aufbereitung/Sound-Aufbereitung.html

Keine Installation, kein Konto. Alles läuft in deinem Browser, es wird nichts hochgeladen.

---

## Funktionen

- **Eingabe:** WAV, MP3, OGG, M4A und FLAC per Drag & Drop oder Dateiauswahl
- **Ausgabe:** WAV, PCM 16 Bit, Mono
- **Abtastrate:** 44.100, 32.000, 22.050 (empfohlen), 16.000 oder 11.025 Hz
- **Lautsprecher-Filter:** schneidet Bässe ab, die der Lautsprecher nicht wiedergeben kann
  | Einstellung | Lautsprecher | Filter ab |
  |---|---|---|
  | Klein | bis 28 mm | 250 Hz |
  | Mittel | 28–40 mm | 150 Hz |
  | Groß | ab 40 mm | 80 Hz |
  | Box | im Gehäuse | 40 Hz |
  | Aus | – | – |
- **Lautstärke angleichen:** jede Datei auf −1 dB Spitze
- **Leise Stellen anheben:** Kompressor, damit Sounds neben dem Motorgeräusch hörbar bleiben
- **Sprache klarer:** leichte Anhebung um 2,5 kHz für Durchsagen
- **Stille kürzen:** am Anfang und Ende, spart Speicher und Startverzögerung
- **Loop-Schutz:** Dateien mit „loop“ im Namen werden nie gekürzt (pro Datei umschaltbar)
- **Dateinamen bereinigen:** Kleinschreibung, Umlaute und Leerzeichen ersetzen, z. B. `Hupe kurz.mp3` → `hupe_kurz.wav`
- **Vorschau:** Wellenform, Original und Ergebnis anhören
- **Übersicht:** Gesamtgröße und Gesamtlänge aller Sounds
- **Speichern:** einzeln als WAV oder alle zusammen als ZIP

## So geht's

1. Tool öffnen: https://ziege-one.github.io/RC-Sound-Aufbereitung/Sound-Aufbereitung.html
2. Abtastrate und Lautsprecher-Filter passend zu deinem Modul und Lautsprecher wählen
3. Sounddateien in das Feld ziehen
4. Mit „▶ Ergebnis“ probehören
5. Einzeln speichern oder „Alle als ZIP speichern“
6. Dateien auf dein Soundmodul laden

## Tipps

- **22.050 Hz** ist ein guter Kompromiss aus Klang und Speicherplatz. 44.100 Hz nur, wenn genug Speicher da ist.
- Den **Motor-Loop** `loop.wav` nennen, dann wird er automatisch nicht gekürzt.
- Bei kleinen Lautsprechern den Filter nicht ausschalten. Bässe unter der Grenze bringen keinen Klang, kosten aber Leistung und verzerren.

## Browser

Getestet mit Chrome. Edge und Firefox sollten ebenfalls funktionieren. Welche Formate gelesen werden können (z. B. M4A), hängt vom Browser ab.

## Links

- 🎥 YouTube: https://www.youtube.com/@DerRCModellbauer
- 🛒 Shop: https://derrcmodellbauer.de
- ⚡ Web-Flasher: https://ziege-one.github.io/Der_RC_Modellbauer_Web_Flash/flash.html
