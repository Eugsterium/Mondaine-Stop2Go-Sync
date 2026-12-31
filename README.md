# Stop2Go Sync – Android

Unabhängige App für die Mondaine Stop2Go-Bluetooth-Wanduhr. Sie überträgt die Zeit des Handys an die Uhr, auf Wunsch automatisch nach einem Wochenplan.

## Aktuelle veröffentlichte Version: 1.5

[Stop2Go Sync 1.5 herunterladen (.apk)](https://github.com/Eugsterium/Mondaine-Stop2Go-Sync/releases/download/v1.5/Stop2Go-Sync-1.5.apk) · [Release und SHA-256](https://github.com/Eugsterium/Mondaine-Stop2Go-Sync/releases/tag/v1.5) · [Alle Versionen](https://github.com/Eugsterium/Mondaine-Stop2Go-Sync/releases)

1. Lade die APK aus diesem GitHub-Release auf dein Android-Handy.
2. Öffne die Datei. Falls Android danach fragt, erlaube deinem Browser oder Dateimanager die Installation aus dieser Quelle. Diese Erlaubnis kannst du danach wieder deaktivieren.
3. Für eine Aktualisierung installiere die neue, passend signierte APK über die bestehende App; eine Deinstallation kann lokale Einstellungen und Wochenpläne löschen. Bei einer Signaturwarnung nicht einfach deinstallieren.

## Ausblick: Version 1.6

Version 1.6 befindet sich als Release-Kandidat in der Geräte- und Freigabeprüfung. Geplant sind der automatische Abgleich mehrerer kompatibler Uhren, die geführte manuelle Uhr-Auswahl, eine klarere °C/°F-Wahl sowie Verbesserungen bei Zuverlässigkeit und Bedienung. Der aktuelle Download bleibt 1.5.

[Entwicklungsstand und Freigabeprüfungen](docs/ENTWICKLUNGSSTAND-1.6.md)

## Erster Abgleich

1. Bluetooth einschalten und die Wanduhr in Reichweite bringen.
2. **Sync → Jetzt synchronisieren** öffnen und der App die angeforderte Bluetooth-Freigabe erteilen. Sie sucht die Uhr mit dem Gerätenamen `MMT_CLOCK`, auch wenn deren Bluetooth-Adresse gewechselt hat.
3. Unter **Letzter Versuch** findest du das Ergebnis. Für automatische Abgleiche **Termin hinzufügen**, Wochentag und Zeit wählen und den Wochenplan aktivieren. Erlaube genaue Alarme, falls Android danach fragt.

Für den Wochenplan muss Bluetooth beim Termin eingeschaltet sein. Die App darf geschlossen werden; nach **Beenden erzwingen** in Android muss sie einmal erneut geöffnet werden.

## Bedienung

| Tab | Funktionen |
| --- | --- |
| **Sync** | Sofort abgleichen, nächsten Termin ansehen, Wochenplan bearbeiten oder pausieren. |
| **Einstellungen** | Stop2Go umschalten, Temperatur anzeigen, °C/°F wechseln, Uhrzeit manuell stellen. Beim Öffnen liest die App Modus und Temperatur, ohne die Zeit zu verändern. |
| **Benachrichtigungen** | Meldungen für erfolgreiche und fehlgeschlagene Abgleiche getrennt ein- oder ausschalten. |

**Zeiger richten:** Unter **Einstellungen** die Kalibrierung öffnen und die Uhr anhalten. Zeiger bei Bedarf schrittweise bewegen, die sichtbare Stellung ablesen und Stunde, Minute sowie Sekunde eingeben. Die App fährt eine Referenz an. Mit dem Zifferblatt vergleichen und bestätigen, um die Uhr wieder zu starten.

## Voraussetzungen und Datenschutz

Android ab API 26 (Android 8), Bluetooth LE. Version 1.5 zielt auf API 37. Wochenplan, Einstellungen und letzter Messwert bleiben lokal gespeichert. Die App benötigt keinen Internetzugriff.

[Frage stellen oder Fehler melden](https://github.com/Eugsterium/Mondaine-Stop2Go-Sync/issues) · [Lizenz](LICENSE)

Dieses Projekt ist unabhängig von Mondaine.
