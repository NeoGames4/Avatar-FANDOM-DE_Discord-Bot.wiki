Im folgenden Artikel wird Schritt für Schritt beschrieben, wie der Bot konfiguriert werden sollte und kann.

# Schritt 1: Einladung
1.1 Klicke [hier](https://discord.com/oauth2/authorize?client_id=779835391317508136&permissions=940042304&scope=bot) um auf die Einladungsseite des Bots zu gelangen. Wähle den Server aus, auf welchem der Bot aktiv sein soll und drücke "Weiter".
<br>
1.2 Im Folgefenster wirst Du gebeten, alle vom Bot angefragten Berechtigungen zu autorisieren. Es wird empfohlen, alle Berechtigungen zu akzeptieren, um ein anständiges Funktionieren gewährleisten zu können. Unten findest Du eine Liste, in welcher nochmal alle Berechtigungen, sowie deren Zweck und Priorität zu finden sind. Klicke zuletzt auf "Autorisieren". Der Bot sollte nun dem Server beitreten.

# Schritt 2: %settings-Konfiguration
2.1 Überprüfe zunächst die Reaktionsfähigkeit des Bots. Nutze dazu am Besten %help und siehe dich erstmal um. Falls der Bot nicht reagiert, versuche in einer sonst leeren Nachricht zu @erwähnen. Falls er weiterhin nicht reagiert, vergewissere Dich, dass der Bot in diesem Kanal über Lese- und Schreibberechtigungen verfügt. Bei weiteren Problemen, besuche [[Hilfe]] oder den [[Testserver|Allgemeines]].
<br>
2.2 Nachdem Du Dich ein wenig mit dem Bot anvertraut hast (indem Du beispielsweise ein paar Befehle [siehe `%help` oder [[Funktionen]]] ausprobiert hast), kannst Du %settings verwenden um die Einstellungsübersicht zu öffnen. Die Einstellungsübersicht ist unterteilt in drei Abschnitte: Bot, Wiki und Verifikation. Jeder Abschnitt verfügt über diverse Einstellungen. Durch ein Schweben des Mauszeigers über den Einstellungsnamen lässt sich eine kurze Beschreibung anzeigen. Neben dem blau-markierten Einstellungsnamen ist der derzeitig zugeordnete Wert gelistet. Unter der Einstellung wird in einem Zitatblock beschrieben, wie die entsprechende Einstellung verändert werden kann.
## Präfix
Der Präfix ist der Textabschnitt vor jedem Befehl. Standardmäßig besteht er aus einem Prozentzeichen ('%'). Durch diesen Präfix wird dem Bot eine Befehlsanfrage signalisiert. Durch `%settings prefix <Präfix/reset>` kann der Präfix (zurück)gesetzt werden.<br>
Beispiel: `%settings prefix w!` ändert den Präfix auf w!. Künftig muss dann beispielsweise `w!help` oder `w!settings` verwendet werden.<br>
Durch das @erwähnen des Bots in einer sonst leeren Nachricht kann durch das Einbinden von "prefix-reset" der Präfix zurückgesetzt werden.

## Shortcut-Präfix
Der Shortcut-Präfix ist der Präfix für die [[Shortcut-Befehle|Shortcuts]]. Er besteht standardmäßig aus einem Punkt ('.'). Durch die Eingabe von `%settings shortcut-prefix <Präfix/off/reset>` kann der Präfix (zurück)gesetzt werden. Wird 'off' als Argument verwendet, so werden Shortcuts serverweit deaktiviert.<br>
Beispiel: `%settings shortcut-prefix !` ändert den Shortcut-Präfix auf !.<br>
Auch dieser Präfix kann durch ein Erwähnen des Bots sowie der Einbindung von "prefix-reset" zurückgesetzt werden. Der Shortcut-Präfix kann nicht dem (Haupt)präfix entsprechen.

## AdM-Benachrichtigung
Durch diese Einstellung kann die [[AdM-Benachrichtigung|Benachrichtigungen]] aktiviert werden. Das geschieht durch das Setzen eines Textkanals mit `%settings adm-notification <#kanal/off>`. Durch das Angeben von 'off' kann die Funktion deaktiviert werden.<br>
Beispiel: `%settings adm-notification #adm`

## RecentChanges-Benachrichtigung
Ist diese Option aktiviert, benachrichtigt der Bot die Nutzer des entsprechenden Kanals bei Aktivitäten (Bearbeitungen, Beiträge, …) im Wiki (siehe [[Benachrichtigungen]]). Diese Option lässt sich mit `%settings recentchanges-notification <#Kanal/off>` konfigurieren. Auch hier kann die Funktion durch ein 'off' wieder deaktiviert werden.<br>
Beispiel: `%settings recentchanges-notification #recent-changes`

## Artikel-Hyperlink-Einbettungen
[[Automatische Einbettungen|Artikel-Hyperlink-Einbettung]] von Hyperlinks in Textnachrichten der Nutzer können durch `%settings article-embeds <on/off>` aktiviert oder deaktiviert werden.<br>
Beispiel: `%settings article-embeds on`

## Verification-Role
Mit dem `%settings verification-role <Rollen-ID/off>`-Befehl kann die Verifikationsrolle festgelegt werden (siehe [[Verifikationssystem]]). Durch die Angabe von 'off' wird die Funktion serverweit deaktiviert. Um die gewünschte Rollen-ID zu erhalten, gehe in die Benutzereinstellungen (über das Zahnrad unten links), dann zu "Erweitert" und aktiviere die Option "Entwicklermodus". Nun wechsle in die Servereinstellungen, klicke auf "Rollen" und drücke durch einen Rechtsklick auf die gewünschte künftige Verification-Role und wähle "ID kopieren". Die Rollen-ID sollte sich jetzt in Deiner Zwischenablage befinden und über STRG+v (Windows & Linux) beziehungsweise CMD+v (macOS) eingefügt werden können.<br>
Beispiel: `%settings verification-role 123456787654321`

## Anti-Verification-Role
Die Anti-Verification-Role als Gegenstück zur Verification-Role kann mit `%settings anti-verification-role <Rollen-ID/off>` definiert werden. Die Funktion dieser Rolle kann unabhängig von der allgemeinen Verifikationsfunktion durch die Angabe von "off" deaktiviert werden.<br>
Beispiel: `%settings anti-verification-role 123456787654321`

# Hilfe
Du kannst Dich gerne jederzeit auf dem [Bot-Testserver](https://discord.com/invite/hj6DqeaQJS) melden, falls Du Hilfe benötigen solltest oder etwaige Probleme aufgetreten sind (besonders bei Letzterem bitten wir gar darum). Ansonsten könnte [[Hilfe]] weiterhelfen.

# Berechtigungen
<html>
<table style="undefined;table-layout: fixed; width: 748px">
<colgroup>
<col style="width: 165px">
<col style="width: 197px">
<col style="width: 386px">
</colgroup>
<thead>
  <tr>
    <th>Berechtigungstitel</th>
    <th>Berechtigungstitel (original)</th>
    <th>Anmerkung</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Nachrichten senden</td>
    <td>Send messages</td>
    <td>Wird vorausgesetzt</td>
  </tr>
  <tr>
    <td>Links einbetten</td>
    <td>Embed links</td>
    <td>Wird vorausgesetzt</td>
  </tr>
  <tr>
    <td>Dateien anhängen</td>
    <td>Attach files</td>
    <td>Wird vorausgesetzt</td>
  </tr>
  <tr>
    <td>Nachrichten verwalten</td>
    <td>Manage messages</td>
    <td>Strikt empfohlen (für mehrere Funktionen vorausgesetzt)</td>
  </tr>
  <tr>
    <td>Rollen verwalten</td>
    <td>Manage roles</td>
    <td>Strikt empfohlen (für das Verifikationssystem vorausgesetzt)</td>
  </tr>
  <tr>
    <td>Nicknames verwalten</td>
    <td>Manage nicknames</td>
    <td>Strikt empfohlen (für das Verifikationssystem vorausgesetzt)</td>
  </tr>
  <tr>
    <td>WebHooks verwalten</td>
    <td>Manage webhooks</td>
    <td>Strikt empfohlen (für die Hyperlink-Konvertierung vorausgesetzt)</td>
  </tr>
  <tr>
    <td>Reaktionen hinzufügen</td>
    <td>Add reactions</td>
    <td>Strikt empfohlen (speziell für die Hyperlink-Konvertierung nützlich, wird in weiteren Systemen verwendet)</td>
  </tr>
  <tr>
    <td>Nachrichtenverlauf anzeigen</td>
    <td>Read message history</td>
    <td>Empfohlen</td>
  </tr>
  <tr>
    <td>Erwähne @everyone, @here und "Alle Rollen"</td>
    <td>Mention @everyone, @here and all roles</td>
    <td>Empfohlen</td>
  </tr>
  <tr>
    <td>Externe Emojis verwenden</td>
    <td>Use external emojis</td>
    <td>Empfohlen (um Designfehler beispielsweise im Pet-Shop zu vermeiden)</td>
  </tr>
  <tr>
    <td>Administrator</td>
    <td>Administrator</td>
    <td>Empfohlen (um Fehler welche durch einen Mangel einer Berechtigung entstehen könnten vollkommen zu präventieren)</td>
  </tr>
</tbody>
</table>
</html>