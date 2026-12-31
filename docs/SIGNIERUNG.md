# Stop2Go APK-Signierung mit eigenem Schlüssel

Die bisherige öffentliche APK 1.5 bleibt unverändert. Das Repo enthält keinen privaten Quellcode. Dieser Workflow nimmt eine vom Betreiber bereitgestellte APK, signiert sie nach manueller Freigabe und fügt das Ergebnis ausschließlich einem unveröffentlichten Release-Entwurf hinzu. Er baut keine App aus Quellcode, veröffentlicht nichts und überschreibt keine bestehenden Dateien. Der ursprüngliche 1.5-Schlüssel und ein neu erzeugter Schlüssel sind nicht austauschbar.

## Einmalige Einrichtung

1. Lokalen PKCS12-Schlüssel (Alias `stop2go`) mit sicherem Passwort erstellen oder vorhandenen Schlüssel nutzen. Separat verschlüsseltes Backup und Passwort sichern.
2. GitHub: Settings → Environments → New environment → `apk-signing`. Unter Deployment branches and tags ausschließlich den Branch `main` erlauben. Falls gewünscht und ein weiterer vertrauenswürdiger Prüfer verfügbar ist, Required reviewers einrichten. Workflow-Änderungen und Zugriff auf main auf vertrauenswürdige Maintainer beschränken.
3. In diesem Environment (nicht im Repository-Code) zwei Environment secrets hinzufügen:
   - `STOP2GO_KEYSTORE_BASE64`: Base64 des passwortgeschützten PKCS12-Containers, direkt aus dem lokalen Rechner kopieren, niemals in Chat, Dateien oder Git übertragen.
   - `STOP2GO_KEYSTORE_PASSWORD`: das Passwort des Containers.
4. Unter Environment variables `STOP2GO_CERT_SHA256`: SHA-256-Zertifikatsfingerabdruck des lokal verifizierten Schlüssels. Öffentliches Zertifikat, kein privater Schlüssel. Das Format mit oder ohne Doppelpunkte ist zulässig.

Windows PowerShell (für den Base64-Wert direkt in die Zwischenablage, nicht ins Terminal schreiben):

~~~powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("$env:USERPROFILE\APK-Schluessel\Stop2Go-release.p12")) | Set-Clipboard
~~~

Den Wert sofort im GitHub-Secret einfügen und danach die Zwischenablage überschreiben. Nicht in eine Cloud-Zwischenablage kopieren (Windows Zwischenablageverlauf und Gerätesynchronisation vorher deaktivieren). Der Cloud-Runner erhält den Schlüssel nur während eines genehmigten Workflows; GitHub-Secrets schützen die Speicherung, sind aber kein Hardware-Sicherheitsmodul. Wer Zugriff auf vertrauenswürdige Workflow-Änderungen hat, kann einen Signaturschlüssel prinzipiell missbrauchen.

## Ablauf pro Version

- APK im privaten Build-Projekt erzeugen; Paketkennung `ch.clocktools.stop2go`, Versionsname passend zum Tag, Versionscode für normale Updates strikt erhöhen. Keine Änderung des App-Paketnamens.
- In diesem Repository über Releases → Draft a new release einen neuen Entwurf mit explizitem eigenem Tag erstellen, z. B. `v1.5-neuer-schluessel` für den einmaligen Übergang oder `v1.6` für einen nächsten Release. Noch nicht veröffentlichen. Die APK als `Stop2Go-input.apk` hochladen. Den SHA-256-Wert der exakt hochgeladenen Datei berechnen:

~~~powershell
(Get-FileHash .\Stop2Go-input.apk -Algorithm SHA256).Hash
~~~

- Unter Actions → Stop2Go APK signieren → Run workflow den Branch main, Entwurfstag und SHA-256 eintragen. Keine Veröffentlichung oder Bearbeitung des Entwurfs während des laufenden Jobs. Der Workflow prüft den Eingabehash, App-ID, Version, Signatur und erwarteten Zertifikatsfingerabdruck und lädt die signierte Datei nur zum Entwurf hoch. Bestehende Ausgaben werden nicht ersetzt.
- Ergebnis aus dem Entwurf herunterladen, Signatur nochmals lokal prüfen, die APK auf dem vorgesehenen Handy testen. Bei einem neuen Schlüssel muss die bestehende App in der Regel einmal deinstalliert werden; lokale Einstellungen können dabei verloren gehen. Erst nach bewusster Entscheidung und Sicherung den Übergang vollziehen.
- Vor einer späteren öffentlichen Veröffentlichung die temporäre `Stop2Go-input.apk` aus dem Entwurf entfernen; nur geprüfte signierte APK veröffentlichen. Den öffentlichen Download und Versionshinweise getrennt aktualisieren. Keine Schlüsseldateien veröffentlichen.

## Abnahme

Lokal am 31. Dezember 2026 geprüft: Die tatsächlich veröffentlichte 1.5-APK wurde mit einem synthetischen PKCS12-Testschlüssel und offiziellen Build-Tools 36.0.0 neu signiert und erfolgreich mit apksigner und zipalign verifiziert. Die Workflow-Schritte wurden mit simuliertem GitHub-API-Verkehr ausgeführt: falscher Eingabehash, falsche Paketkennung, falscher Zertifikatsfingerabdruck und bereits veröffentlichter Release wurden abgewiesen; Entwurfs-Upload und Bereinigung funktionierten in der Simulation. Der Testschlüssel wurde nicht veröffentlicht und darf nicht als Release-Schlüssel dienen. Der echte GitHub-Actions-Lauf und der Gerätetest stehen noch aus. Zuerst mit einem unveröffentlichten Entwurf testen; erst nach erfolgreicher persönlicher Prüfung veröffentlichen. Der Runner benötigt Android Build-Tools 36.0.0, Java, gh, curl und jq; bei fehlendem Tool bewusst anhalten.

Offizielle Referenzen:
- https://developer.android.com/tools/apksigner
- https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets
- https://docs.github.com/en/rest/releases/assets
