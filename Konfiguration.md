Im folgenden Artikel wird Schritt für Schritt beschrieben, wie der Bot konfiguriert werden kann.

# Schritt 1: Einladung
1.1 Klicke [hier](https://discord.com/oauth2/authorize?client_id=779835391317508136&permissions=940042304&scope=bot) um auf die Einladungsseite des Bots zu gelangen. Wähle den Server aus, auf welchem der Bot aktiv sein soll und drücke "Weiter".
<br>
1.2 Im Folgefenster wirst Du gebeten, alle vom Bot angefragten Berechtigungen zu autorisieren. Es wird empfohlen, alle Berechtigungen zu akzeptieren, um eine anständige und erwartungsgemäße Funktionsweise gewährleisten zu können. Unter [[Allgemeines]] oder auch unten findest Du eine Liste, in welcher nochmal alle Berechtigungen, sowie deren Zweck und Priorität zu finden sind. Klicke zuletzt auf "Autorisieren". Der Bot sollte nun dem Server beitreten.

# Schritt 2: %settings-Konfiguration
2.1 Überprüfe zunächst die Reaktionsfähigkeit des Bots. Nutze dazu am Besten %help und siehe dich erstmal um. Falls der Bot nicht reagiert, versuche in einer sonst leeren Nachricht den Bot zu @erwähnen. Falls er weiterhin nicht reagiert, vergewissere Dich, dass der Bot in diesem Kanal über Lese- und Schreibberechtigungen verfügt. Bei weiteren Problemen, besuche [[Hilfe]] oder den [[Testserver|Allgemeines]].
<br>
2.2 Nachdem Du Dich ein wenig mit dem Bot anvertraut hast (indem Du beispielsweise ein paar Befehle [siehe `%help` oder [[Funktionen]]] ausprobiert hast), kannst Du über `%settings` die Einstellungsübersicht öffnen. Die Einstellungsübersicht ist unterteilt in mehrere Seiten mit diversen Einstellungen. Über die äußersten Buttons unterhalb der Nachricht können durch diese navigiert werden.

## Präfix
Der Präfix ist der Textabschnitt vor jedem Befehl. Standardmäßig besteht er aus einem Prozentzeichen ('%'). Durch diesen Präfix wird dem Bot eine Befehlsanfrage signalisiert. Seine Länge kann zwischen 1 bis 5 (beide inklusive) Zeichen betragen, darf aber weder mit einem Punkt ('.'), noch mit dem Shortcut-Präfix beginnen.

## Shortcut-Präfix
Der Shortcut-Präfix ist der Präfix für die [[Shortcut-Befehle|Shortcuts]]. Er besteht standardmäßig aus einem Punkt ('.') und kann ebenfalls zwischen 1 und 5 Zeichen lang sein. Indem "off" angegeben oder das Textfeld leer gelassen wird können Shortcuts serverweit deaktiviert werden. Der Shortcut-Präfix darf nicht mit einem Prozentzeichen ('%') oder dem (Haupt-)Präfix beginnen.

## AdM-Benachrichtigung
Durch diese Einstellung kann die [[AdM-Benachrichtigung|Benachrichtigungen]] aktiviert werden. Dafür ist das Angeben eines bestimmten Textkanals erforderlich. In diesem werden dann die Servermitglieder nach einer neuen Wahl des Artikel des Monats benachrichtigt.

## AdM-Wahlbenachrichtigung
Indem eine AdM-Wahlbenachrichtigungsrolle gesetzt wird, können sich Servermitglieder zur Wahl des Artikel des Monats über die entsprechende Rolle @erwähnen lassen. Zudem kann ein Textkanal festgelegt werden, welcher für diese [[Benachrichtigungen]] verwendet wird.<br>Ferner ist es möglich, den Befehl `%adm-vote-role` zu aktivieren oder zu deaktivieren. Durch diesen Befehl können sich Mitglieder selbstständig die Rolle zuweisen oder entfernen lassen.<br>Über `%adm-vote-dialog` hingegen kann die Serveradministration eine Nachricht generieren lassen, über welche über einen Button ebenfalls die Rolle gewonnen oder entnommen werden kann.

## Letzte Änderungen-Benachrichtigung
Ist diese Option aktiviert, benachrichtigt der Bot die Nutzer des entsprechenden Textkanals bei Aktivitäten (Bearbeitungen, Beiträge, …) im Wiki (siehe [[Benachrichtigungen]]).

## Artikel-Hyperlink-Einbettungen
Durch [[diese Funktion|Artikel-Hyperlink-Einbettung]] werden Artikelerwähnungen wie "`[[Aang]]`" automatisch in anklickbare Hyperlinks umgewandelt.

## Verifizierung
Der Bot erlaubt es zudem das [[Verifikationssystem]] zu aktivieren. Dafür kann eine Verifizierungsrolle und optional auch eine Anti-Verifizierungsrolle konfiguriert werden. Servermitglieder, welche über `%verifiy` den Besitz ihres Fandom-Accounts verifiziert haben erhalten dann die Verifizierungsrolle. Andernfalls wird ihnen die Anti-Verifizierungsrolle zugewiesen – sofern diese gegeben ist.

# Hilfe
Du kannst Dich gerne jederzeit auf dem [Bot-Testserver](https://discord.com/invite/hj6DqeaQJS) melden, falls Du Hilfe benötigen solltest oder etwaige Probleme aufgetreten sind (besonders bei Letzterem bitten wir darum). Ansonsten könnte auch [[Hilfe]] helfen.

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
    <td>Strikt empfohlen (für das Verifikationssystem und die Zuweisung der AdM-Wahlbenachrichtigungsrolle vorausgesetzt)</td>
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
    <td>Externe Emojis verwenden</td>
    <td>Use external emojis</td>
    <td>Strikt empfohlen (um Designfehler der Figuren und weiterer Darstellungen zu vermeiden)</td>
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
    <td>Reaktionen hinzufügen</td>
    <td>Add reactions</td>
    <td>Empfohlen</td>
  </tr>
  <tr>
    <td>Administrator</td>
    <td>Administrator</td>
    <td>Empfohlen (um Fehler durch mangelnde Berechtigungen vollkommen zu präventieren)</td>
  </tr>
</tbody>
</table>
</html>