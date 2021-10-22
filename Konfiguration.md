Im folgenden Artikel wird Schritt für Schritt beschrieben, wie der Bot konfiguriert werden sollte und kann.

# Schritt 1: Einladung
1.1 Klicke [hier](https://discord.com/oauth2/authorize?client_id=779835391317508136&permissions=940042304&scope=bot) um auf die Einladungsseite des Bots zu gelangen. Wähle den Server aus, auf welchem der Bot aktiv sein soll und drücke "Weiter".
<br>
1.2 Im Folgefenster wirst Du gebeten, alle vom Bot angefragten Berechtigungen zu autorisieren. Es wird empfohlen, alle Berechtigungen zu akzeptieren, um ein anständiges Funktionieren gewährleisten zu können. Unten findest Du eine Liste, in welcher nochmal alle Berechtigungen, sowie deren Zweck und Priorität zu finden sind. Klicke zuletzt auf "Autorisieren". Der Bot sollte nun dem Server beitreten.

# Schritt 2: %settings-Konfiguration
2.1 Überprüfe zunächst die Reaktionsfähigkeit des Bots. Nutze dazu am Besten %help und siehe dich erstmal um. Falls der Bot nicht reagiert, versuche in einer sonst leeren Nachricht zu @erwähnen. Falls er weiterhin nicht reagiert, vergewissere Dich, dass der Bot in diesem Kanal über Lese- und Schreibberechtigungen verfügt. Bei weiteren Problemen, besuche [[Hilfe]] oder den [[Testserver|Allgemeines]].
<br>
2.2 Nachdem Du Dich ein wenig mit dem Bot vertraut fühlst, verwende %settings um die Einstellungsübersicht zu öffnen. Die Einstellungsübersicht ist unterteilt in drei Abschnitte: Bot, Wiki und Verifikation. Jeder Abschnitt verfügt über diverse Einstellungen. Durch ein Schweben des Mauszeigers über den Einstellungsnamen lässt sich eine kurze Beschreibung anzeigen. Neben dem blau-markierten Einstellungsnamen ist der derzeitig zugeordnete Wert gelistet. Unter der Einstellung wird in einem Zitatblock beschrieben, wie die entsprechende Einstellung verändert werden kann.
## Präfix
Der Präfix ist der Textabschnitt vor jedem Befehl. Standardmäßig besteht er aus einem Prozentzeichen ('%'). Durch diesen Präfix wird dem Bot eine Befehlsanfrage signalisiert. Durch `%settings prefix <prefix/reset>` kann der Präfix (zurück)gesetzt werden.<br>
Beispiel: `%settings prefix w!` ändert den Präfix auf w!. Künftig muss dann beispielsweise `w!help` oder `w!settings` verwendet werden.<br>
Durch das @erwähnen des Bots in einer sonst leeren Nachricht kann durch das Einbinden von "prefix-reset" der Präfix zurückgesetzt werden.

## Shortcut-Präfix
Der Shortcut-Präfix ist der Präfix für die [[Shortcut-Befehle|Shortcuts]]. Er besteht standardmäßig aus einem Punkt ('.'). Durch die Eingabe von `%settings shortcut-prefix <prefix/off/reset>` kann der Präfix (zurück)gesetzt werden. Wird 'off' als Argument verwendet, so werden Shortcuts serverweit deaktiviert.<br>
Beispiel: `%settings shortcut-prefix !` ändert den Shortcut-Präfix auf !.<br>
Auch dieser Präfix kann durch ein Erwähnen des Bots sowie der Einbindung von "prefix-reset" zurückgesetzt werden. Der Shortcut-Präfix kann nicht dem (Haupt)präfix entsprechen.

## AdM-Benachrichtigung
Durch diese Einstellung kann die [[AdM-Benachrichtigung]] aktiviert werden. Das geschieht durch das Setzen eines Textkanals mit `%settings adm-notification <channel as mention/off>`. Durch das Angeben von 'off' kann die Funktion deaktiviert werden.<br>
Beispiel: `%settings adm-notification #adm`

## RecentChanges-Benachrichtigung
Ist diese Option aktiviert, benachrichtigt der Bot die Nutzer des entsprechenden Kanals bei Aktivitäten (Bearbeitungen, Beiträge, …) im Wiki (siehe [[RecentChanges-Benachrichtigung]]). Diese Option lässt sich mit `%settings recentchanges-notification <channel as mention/off>` konfigurieren. Auch hier kann die Funktion durch ein 'off' wieder deaktiviert werden.<br>
Beispiel: `%settings recentchanges-notification #recent-changes`

## Artikel-Hyperlink-Einbettungen
[[Automatische Einbettungen|Artikel-Hyperlink-Einbettung]] von Hyperlinks in Textnachrichten der Nutzer können durch `%settings article-embeds <on/off>` aktiviert oder deaktiviert werden.
Beispiel: `%settings article-embeds on`

## Verification-Role

## Anti-Verification-Role

# Berechtigungen