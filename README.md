# Stop2Go Sync

Unabhängige Android-App für die Mondaine Stop2Go-Bluetooth-Wanduhr. Sie überträgt die Handyzeit an die Uhr, auf Wunsch automatisch zu mehreren Zeiten pro Woche.

## Für Android herunterladen

[Stop2Go Sync 1.5 für Android herunterladen (.apk)](https://github.com/Eugsterium/Mondaine-Stop2Go-Sync/releases/download/v1.5/Stop2Go-Sync-1.5.apk) · [Alle Versionen](https://github.com/Eugsterium/Mondaine-Stop2Go-Sync/releases)

Öffne die Datei und bestätige die Installation. Falls Android nachfragt, erlaube deinem Browser oder Dateimanager die Installation aus dieser Quelle.

## Erster Abgleich

1. Schalte Bluetooth am Handy ein und bring die Uhr in Reichweite.
2. Öffne **Sync → Jetzt synchronisieren** und erteile die angeforderte Bluetooth-Freigabe. Die App sucht bei jedem Versuch die Uhr mit dem Gerätenamen `MMT_CLOCK`. Das funktioniert auch nach einem Wechsel der Bluetooth-Adresse.
3. Unter **Letzter Versuch** findest du das Ergebnis. Für regelmässige Abgleiche wähle **Termin hinzufügen**, stelle Wochentag und Uhrzeit ein und aktiviere den Wochenplan. Erteile die Freigabe für genaue Alarme, wenn Android danach fragt.

Bei aktiviertem Wochenplan darfst du die App schliessen. Bluetooth muss zum Termin eingeschaltet sein. Nach **Beenden erzwingen** in den Android-Einstellungen öffne die App einmal erneut.

## Bedienung

| Tab | Funktionen |
| --- | --- |
| **Sync** | Sofort abgleichen, den nächsten Termin sehen und den Wochenplan bearbeiten oder pausieren. |
| **Einstellungen** | Stop2Go umschalten, Temperatur anzeigen, zwischen °C und °F wechseln und die Uhrzeit manuell stellen. Beim Öffnen des Tabs liest die App Modus und Temperatur per Bluetooth. Die Uhrzeit bleibt dabei unverändert. |
| **Benachrichtigungen** | Meldungen für erfolgreiche und fehlgeschlagene Abgleiche getrennt ein- oder ausschalten. |

**Zeiger richten:** Öffne unter **Einstellungen** die Kalibrierung und halte die Uhr an. Bewege die Zeiger bei Bedarf schrittweise. Lies dann die sichtbare Stellung ab und gib Stunde, Minute und Sekunde ein. Die App fährt eine Referenz an. Vergleiche sie mit dem Zifferblatt und bestätige, um die Uhr wieder zu starten.

## Kompatibilität und Datenschutz

Version 1.5 unterstützt Android-Geräte mit Bluetooth LE ab API 26 und zielt auf Android 17 (API 37). Sie speichert Wochenplan, Einstellungen und den letzten Messwert lokal auf dem Handy und benötigt keinen Internetzugriff.

[Frage stellen oder Fehler melden](https://github.com/Eugsterium/Mondaine-Stop2Go-Sync/issues)

Dieses Projekt ist unabhängig von Mondaine.
