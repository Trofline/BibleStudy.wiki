# Häufige Fragen

## Kostet BibleStudy etwas?
Nein. Das Programm ist freie Software unter der [MIT-Lizenz](https://github.com/Trofline/BibleStudy/blob/main/LICENSE). Es gibt kein Konto und kein Abo.

## Sind Bibeltexte im Programm enthalten?
Nein. Übersetzungen, Kommentare und Daten werden auf Wunsch von ihren **ursprünglichen Quellen** geladen. Die Lizenz jeder Übersetzung steht in der Fußzeile und unter *Einstellungen → Quellen und Lizenzen*. Es werden nur frei lizenzierte Quellen verwendet. Alle Quellen: [THIRD-PARTY-NOTICES](https://github.com/Trofline/BibleStudy/blob/main/THIRD-PARTY-NOTICES.md).

## Braucht das Programm Internet?
Zum ersten Laden von Übersetzungen und Daten ja, danach arbeitet es mit den heruntergeladenen Daten offline.

## Wo liegen meine Daten?
Installiert: in `%LOCALAPPDATA%\BibleStudy`, getrennt vom Programm. Updates und Neuinstallationen lassen sie unberührt, vor jedem Update wird eine Sicherung gemacht. Portable: im Ordner **Data** neben dem Programm. Beim Entfernen wirst du immer gefragt, ob die Daten bleiben sollen.

## Warum warnt Windows beim Start?
Das Programm ist noch **nicht code-signiert**; eine Signatur kostet Geld, ein Antrag bei einer Stiftung für Open-Source-Projekte ist geplant. Der Installer und alle Dateien haben Prüfsummen (`SHA256SUMS.txt` bei jedem Release), mit denen du prüfen kannst, dass nichts verändert wurde.

## Läuft es auf Mac und Linux?
Es gibt Pakete für Linux und macOS (Apple-Chip und Intel). Sie werden unter Windows gebaut und sind bisher nur auf **einem Intel-Mac** gestartet worden, alles andere ist ungetestet. Rückmeldungen sind willkommen: [Issues](https://github.com/Trofline/BibleStudy/issues).

## Kann ich eine eigene Übersetzung importieren?
Ja, unter *Einstellungen → Eigene Übersetzung importieren*. Importierte Texte bleiben auf deinem Computer und sind nur für deinen privaten Gebrauch. Im Übersetzungs-Knopf kannst du jeder Übersetzung mit dem Stift-Symbol einen **eigenen Namen** geben.

## Kann ich mit anderen gemeinsam studieren?
Ja: direkt mit einer anderen Person, verschlüsselt, ohne Server und ohne Konto. Ihr tauscht zwei kurze Codes aus. Dann geht Chat, geteilte Verse und Dokumente und das Mitverfolgen der Stelle.

## Gibt es KI?
Optional. Ein **MCP-Server** lässt Claude das Programm bedienen, und mit **Ollama** läuft eine lokale KI, bei der keine Daten nach außen gehen. Ohne beides funktioniert alles, was oben steht.

## Wie melde ich einen Fehler oder eine Sicherheitslücke?
Fehler und Wünsche als [Issue](https://github.com/Trofline/BibleStudy/issues). **Sicherheitslücken bitte nicht öffentlich**, sondern über den Reiter *Security* des Repositorys (*Report a vulnerability*), siehe [SECURITY.md](https://github.com/Trofline/BibleStudy/blob/main/SECURITY.md).
