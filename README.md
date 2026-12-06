# May Code

May Code ist ein Programm für die Entwicklung mit Claude: eine flache Oberfläche um Claude-Sessions, gebaut auf dem Kern von Code-OSS. Dieses Repository enthält nur die Installer. Neue Stände kommen von selbst ins Programm.

May Code ist ein privates Werkzeug und wird ohne Gewähr und ohne Anspruch auf Hilfe weitergegeben.

## Installieren

1. Unter [Releases](../../releases/latest) die Datei `MayCodeSetup-x64-<Stand>.exe` herunterladen.
2. Die Datei starten. Das Setup installiert May Code nur für dein Windows-Konto, Administratorrechte braucht es nicht.
3. **Windows warnt beim ersten Mal** („Der Computer wurde durch Windows geschützt“), weil das Setup nicht signiert ist. Auf **Weitere Informationen** und dann auf **Trotzdem ausführen** klicken. Bei Updates aus dem Programm kommt diese Warnung nicht mehr.
4. Im Setup lässt sich wählen:
   - **„Mit May Code öffnen“** im Kontextmenü des Explorers, für Dateien und für Ordner. Beides ist nicht vorgewählt.
   - **May Code als Editor für unterstützte Dateitypen registrieren.** Nicht vorgewählt. Wer das anhakt, öffnet zum Beispiel `.json`- oder `.md`-Dateien per Doppelklick in May Code.
   - **Zu PATH hinzufügen**, damit `may .` im Terminal den aktuellen Ordner in May Code öffnet. Vorgewählt.

## Erster Start

- May Code installiert beim ersten Start die Erweiterung **Claude Code** aus Open VSX. Das dauert einen Moment und braucht Internet.
- Danach meldest du dich in Claude Code mit deinem eigenen Claude-Konto an.
- Die Oberfläche ordnet sich in den ersten zwei, drei Starts noch ein. Das ist so gewollt.

## Updates

- May Code schaut alle paar Stunden hier nach einem neuen Stand und zeigt dann den Hinweis „May Code … ist da.“
- **Aktualisieren** lädt das Setup, prüft seine Prüfsumme, schließt May Code in allen Fenstern und startet es nach dem Update neu. Laufende Claude-Sessions lassen sich danach in Claude Code fortsetzen. Nach ungespeicherten Dateien fragt May Code vorher.
- **Später** blendet den Hinweis für einen Tag aus.
- Von Hand: Befehlspalette (Strg+Umschalt+P), **„Nach Updates suchen“**.
- Einstellungen, angemeldete Konten und Erweiterungen bleiben beim Update erhalten.

## Deinstallieren

Windows-Einstellungen → Apps → Installierte Apps → **May Code** → Deinstallieren. Deine Einstellungen liegen danach noch unter `%USERPROFILE%\.may-code` und `%APPDATA%\May Code`. Wer sie nicht mehr braucht, löscht beide Ordner.
