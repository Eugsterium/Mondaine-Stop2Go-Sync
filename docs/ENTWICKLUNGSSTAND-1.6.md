# Entwicklungsstand Stop2Go Sync 1.6

Stand: 31. Dezember 2026

**1.6 ist ein noch nicht veröffentlichter Release-Kandidat.** Der aktuelle öffentliche Download bleibt [Version 1.5](https://github.com/Eugsterium/Mondaine-Stop2Go-Sync/releases/tag/v1.5).

## Vorgesehene Änderungen

- Präzisere Rückmeldungen für Uhrensuche, Verbindung, zeitliche Übertragung und Fehler.
- Automatischer Wochenabgleich mit mehreren erkannten kompatiblen Uhren: nacheinander, mit getrennten Ergebnissen.
- Manuelle Auswahl bei mehreren Uhren: Uhr kurz anhalten, visuell identifizieren, falsche Uhr wieder starten und Auswahl wiederholen. Die Auswahl darf bei nicht bestätigter Wiederaufnahme nicht fortgesetzt werden.
- Zwei getrennte, horizontal angeordnete Temperatur-Einheiten: **°C | °F**.
- Zuverlässigere Termin- und Berechtigungsprüfung, begrenzte Bluetooth-Suche und bedarfsgerechter Dienstbetrieb.
- Überarbeitete deutsch-, englisch-, französisch-, japanisch- und koreanischsprachige Oberfläche mit weiterhin lokaler Datenverarbeitung. Optionale, lokal löschbare Diagnose.

## Prüf- und Freigabestand

Die Java-Prüfungen wurden ausgeführt. Der Quellstand wurde gegen Android SDK 37 kompiliert, die Ressourcen verlinkt, DEX und APK erzeugt. Eine separate TEST-APK wurde mit einer Testsignatur gebaut und verifiziert. Die tatsächliche Uhrensynchronisierung, Kalibrierung, Energie- und Gerätetests sowie der reguläre Gradle-/Lint-Lauf sind noch offen.

Die Testsignatur ist nicht der bisherige Release-Signaturschlüssel. **Kein öffentliches Update**, bevor die reale Geräteabnahme, der reguläre Release-Build und die Signaturprüfung mit dem bisherigen App-Schlüssel abgeschlossen sind. Die bestehende Installation nicht vorsorglich deinstallieren.

Die App bleibt unabhängig vom Uhrenhersteller und benötigt keine Internetberechtigung. Bluetooth-Gerätename und GATT-Struktur sind keine kryptografische Geräteauthentisierung; mehrere Uhren nur im eigenen vorgesehenen Umfeld verwenden.
