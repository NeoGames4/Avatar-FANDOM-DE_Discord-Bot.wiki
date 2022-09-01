Eine schnelle Übersicht über alle Funktionen.
# Befehle
## Wiki
<html>
<table style="undefined;table-layout: fixed; width: 602px">
<colgroup>
<col style="width: 154px">
<col style="width: 216px">
<col style="width: 100px">
<col style="width: 200px">
</colgroup>
<thead>
  <tr>
    <th>Befehl</th>
    <th>Beschreibung</th>
    <th>Aliase</th>
    <th>Beispiele</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>%news</td>
    <td>Gibt Neuigkeiten der Wiki-Startseite zurück</td>
    <td>/</td>
    <td>%news</td>
  </tr>
  <tr>
    <td>%search &lt;Suchbegriff&gt;</td>
    <td>Gibt Suchergebnisse aus dem Wiki zurück</td>
    <td>%suche</td>
    <td>%search Aang</td>
  </tr>
  <tr>
    <td>%get &lt;Seite|Bild&gt;</td>
    <td>Gibt einen Artikel, eine Benutzerseite oder ein Bild aus dem Wiki wieder. Um eine Kategorie zu laden, Artikelnamen und Kategorie mit einem | trennen. Es kann ein Fragezeichen als Argument angegeben werden, um einen zufälligen Artikel zu erhalten</td>
    <td>%artikel</td>
    <td>%get Aang<br>%get Benutzer:NeoGames4<br>%get Zuko|Geschichte<br>%get Aang beim Jasmin-Drachen.png</td>
  </tr>
  <tr>
    <td>%adm</td>
    <td>Gibt den Artikel des Monats zurück</td>
    <td>/</td>
    <td>%adm</td>
  </tr>
  <tr>
    <td>%blogs</td>
    <td>Gibt die letzten drei Blogbeiträge in einem Menü zurück</td>
    <td>%blog</td>
    <td>%blogs</td>
  </tr>
  <tr>
    <td>%poll</td>
    <td>Gibt die aktuelle Umfrage zurück</td>
    <td>%umfrage</td>
    <td>%poll</td>
  </tr>
  <tr>
    <td>%guide</td>
    <td>Gibt eine Anfängerhilfe zurück</td>
    <td>/</td>
    <td>%guide</td>
  </tr>
  <tr>
    <td>%layouts</td>
    <td>Gibt Vorlagen beziehungsweise Layouts zu den jeweiligen Artikelthemen zurück</td>
    <td>/</td>
    <td>%layouts</td>
  </tr>
  <tr>
    <td>%useful-links</td>
    <td>Gibt eine Liste vieler nützlicher Links zurück</td>
    <td>%links</td>
    <td>%useful-links</td>
  </tr>
  <tr>
    <td>%top</td>
    <td>Gibt die aktuelle Nutzer-Rangliste der Wikipedia zurück</td>
    <td>ranking</td>
    <td>%top</td>
  </tr>
  <tr>
    <td>%verify [&lt;FANDOM-Name&gt;]</td>
    <td>Verifiziert den Besitz eines FANDOM-Accounts (Argument nur nötig, falls der Discord-Nickname nicht dem FANDOM-Namen entspricht)</td>
    <td>/</td>
    <td>%verify<br>%verify NeoGames4</td>
  </tr>
  <tr>
    <td>%discord</td>
    <td>Gibt einen Einladungslink zum Discordserver des deutschsprachigen Avatar Wikis zurück</td>
    <td>/</td>
    <td>%discord</td>
  </tr>
  <tr>
    <td>%stats [&lt;Statistik-ID&gt;] [&lt;Tage&gt;]</td>
    <td>Gibt Statistiken über das Wiki und ihre Verläufe zurück</td>
    <td>/</td>
    <td>%stats<br>%stats edits<br>%stats articles 60</td>
  </tr>
  <tr>
    <td>%wiki</td>
    <td>Gibt aktuelle Aktivitäten im Wiki zurück</td>
    <td>/</td>
    <td>%wiki</td>
  </tr>
  <tr>
    <td>%adm-vote-dialog</td>
    <td>Versendet eine Dialognachricht unter welcher Servermitglieder ihren Besitz der AdM-Wahlbenachrichtigungsrolle verwalten können. Setzt die Berechtigung "Server verwalten" ("Manage server") voraus</td>
    <td>/</td>
    <td>%adm-vote-dialog</td>
  </tr>
  <tr>
    <td>%adm-vote-role</td>
    <td>Weist einem die AdM-Wahlbenachrichtigungsrolle zu oder entfernt diese, sofern der Befehl aktiviert worden ist</td>
    <td>/</td>
    <td>%adm-vote-role</td>
  </tr>
</tbody>
</table>
</html>

## Tools
<html>
<table style="undefined;table-layout: fixed; width: 682px">
<colgroup>
<col style="width: 150px">
<col style="width: 210px">
<col style="width: 100px">
<col style="width: 222px">
</colgroup>
<thead>
  <tr>
    <th>Befehl</th>
    <th>Beschreibung</th>
    <th>Aliase</th>
    <th>Beispiele</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>%user [&lt;Discord-Name#Tag|ID|@Erwähnung&gt;]</td>
    <td>Gibt Accountstatistiken zurück</td>
    <td>%benutzer<br>%benutzerin<br>%benutzer*in</td>
    <td>%user<br>%user @T19S<br>%user Korra2000#1234<br>%user 360101926404358144</td>
  </tr>
  <tr>
    <td>%guild</td>
    <td>Gibt Serverstatistiken wieder</td>
    <td>%server</td>
    <td>%guild</td>
  </tr>
  <tr>
    <td>%dice [&lt;Maximum&gt;]</td>
    <td>Gibt eine Zufallszahl von eins bis sechs, beziehungsweise dem gesetzten Maximum zurück</td>
    <td>/</td>
    <td>%dice<br>%dice 10</td>
  </tr>
  <tr>
    <td>%calc [&lt;Term&gt;]</td>
    <td>Berechnet die gestellte Aufgabe oder stellt ein Problem, falls kein Term gegeben ist</td>
    <td>/</td>
    <td>%calc<br>%calc 12*4<br>%calc abs (-log ( sqrt ( cqrt ( 2^5 * 2) + ((4 * 12) % 3) ) + sin(acos(1)) + (cos(asin(0)) * tan(0) + atan(e0)) + 53 ) / (e2 - (e2 - 2)))</td>
  </tr>
  <tr>
    <td>%iss</td>
    <td>Gibt Daten der ISS und des nächsten Raketenstarts zurück</td>
    <td>/</td>
    <td>%iss</td>
  </tr>
  <tr>
    <td>%wiktionary &lt;Wort&gt;</td>
    <td>Gibt Informationen wie die Definition eines Wortes aus dem Wiktionary zurück</td>
    <td>%dict</td>
    <td>%wiktionary Wort</td>
  </tr>
</tbody>
</table>
</html>

## Avatar
<html>
<table style="undefined;table-layout: fixed; width: 682px">
<colgroup>
<col style="width: 150px">
<col style="width: 210px">
<col style="width: 100px">
<col style="width: 222px">
</colgroup>
<thead>
  <tr>
    <th>Befehl</th>
    <th>Beschreibung</th>
    <th>Aliase</th>
    <th>Beispiele</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>%iroh [&lt;Index&gt;]</td>
    <td>Gibt ein Zitat von Iroh wieder (auf Englisch)</td>
    <td>%quote<br>%zitat</td>
    <td>%iroh<br>%iroh 22</td>
  </tr>
  <tr>
    <td>%fact [&lt;Index&gt;]</td>
    <td>Gibt einen Fakt über Avatar zurück</td>
    <td>%fakt<br>%trivia</td>
    <td>%fact<br>%fact 13</td>
  </tr>
  <tr>
    <td>%trivia-quiz</td>
    <td>Stellt eine Frage über das Avatar-Universum</td>
    <td>%quiz</td>
    <td>%trivia-quiz<br>%trivia-quiz 19</td>
  </tr>
  <tr>
    <td>%map</td>
    <td>Sendet Bilder von Karten über die Welt aus Avatar</td>
    <td>%karte</td>
    <td>%map</td>
  </tr>
  <tr>
    <td>%subreddit</td>
    <td>Gibt einen zufälligen Post aus dem r/AvatarMemes-Subreddit wieder</td>
    <td>%meme</td>
    <td>%subreddit</td>
  </tr>
  <tr>
    <td>%whattodo &lt;Zeitintervall&gt;</td>
    <td>Gibt eine zufällige Aktivität wieder, die in dem gegebenen Intervall zu erledigen wäre</td>
    <td>/</td>
    <td>%whattodo 2d4h13m8s<br>%whattodo 31m</td>
  </tr>
</tbody>
</table>
</html>

## Sonstiges
<html>
<table style="undefined;table-layout: fixed; width: 681px">
<colgroup>
<col style="width: 150px">
<col style="width: 210px">
<col style="width: 100px">
<col style="width: 221px">
</colgroup>
<thead>
  <tr>
    <th>Befehl</th>
    <th>Beschreibung</th>
    <th>Aliase</th>
    <th>Beispiele</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>%tictactoe &lt;@Erwähnung&gt;</td>
    <td>Startet eine Runde Tic Tac Toe gegen eine*n Gegenspieler*in</td>
    <td>/</td>
    <td>%tictactoe @NeoGames4</td>
  </tr>
  <tr>
    <td>%urbandictionary &lt;Wort&gt;</td>
    <td>Gibt die Definition eines Wortes gemäß Urban Dictionary wieder (überwiegend auf Englisch)</td>
    <td>%urban</td>
    <td>%urbandictionary Aang</td>
  </tr>
  <tr>
    <td>%say &lt;Text&gt;</td>
    <td>Sendet eine Nachricht im Namen des Bots</td>
    <td>/</td>
    <td>%say Hallo!</td>
  </tr>
  <tr>
    <td>%pro</td>
    <td>Gibt Informationen bezüglich der Pro-Mitgliedschaft zurück</td>
    <td>%premium</td>
    <td>%pro</td>
  </tr>
  <tr>
    <td>%pro-member</td>
    <td>Sendet eine Liste aller Pro-Mitglieder</td>
    <td>%pro-mitglieder</td>
    <td>%pro-member</td>
  </tr>
  <tr>
    <td>%settings [&lt;Einstellungs-ID&gt;] [&lt;Wert&gt;]</td>
    <td>Öffnet eine Übersicht über die Einstellungen des Bots auf diesem Server (falls keine Argumente gegeben sind). Setzt die Berechtigung "Server verwalten" ("Manage server") voraus</td>
    <td>%einstellungen</td>
    <td>%settings<br>%settings prefix w!</td>
  </tr>
  <tr>
    <td>%bot</td>
    <td>Gibt Informationen über den Bot wieder</td>
    <td>/</td>
    <td>%bot</td>
  </tr>
  <tr>
    <td>%legal</td>
    <td>Gibt rechtliche Informationen bezüglich des Bots wieder (darunter Nutzungsbedingungen und die Datenschutzerklärung)</td>
    <td>%terms<br>%privacy</td>
    <td>%legal</td>
  </tr>
</tbody>
</table>
</html>

## Hilfemenüs
<html>
<table style="undefined;table-layout: fixed; width: 697px">
<colgroup>
<col style="width: 153px">
<col style="width: 215px">
<col style="width: 102px">
<col style="width: 227px">
</colgroup>
<thead>
  <tr>
    <th>Befehl</th>
    <th>Beschreibung</th>
    <th>Aliase</th>
    <th>Beispiele</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>%help [&lt;Befehl&gt;]</td>
    <td>Öffnet ein Hilfemenü über alle gängigen (Obigen) Befehle</td>
    <td>%hilfe</td>
    <td>%help<br>%help get</td>
  </tr>
  <tr>
    <td>.help</td>
    <td>Öffnet ein Hilfemenü zu den Shortcuts</td>
    <td>/</td>
    <td>.help</td>
  </tr>
  <tr>
    <td>%help currency</td>
    <td>Öffnet ein Hilfemenü bezüglich des Currency- und Pet-Systems</td>
    <td>/</td>
    <td>%help currency</td>
  </tr>
</tbody>
</table>
</html>

## Pet- und Currency
<html>
<table style="undefined;table-layout: fixed; width: 965px">
<colgroup>
<col style="width: 190px">
<col style="width: 267px">
<col style="width: 99px">
<col style="width: 127px">
<col style="width: 282px">
</colgroup>
<thead>
  <tr>
    <th>Befehl</th>
    <th>Beschreibung</th>
    <th>Cool-Down</th>
    <th>Aliase</th>
    <th>Beispiele</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>%work</td>
    <td>Stellt der anwendenden Person einen kleinen virtuellen Geldbetrag aus, welcher vom Level, dem Zufall, dem Beruf und der Berufserfahrung abhängt.</td>
    <td>Berufsabhängig (0.0 h bis 4.0 h)</td>
    <td>/</td>
    <td>%work</td>
  </tr>
  <tr>
    <td>%job &lt;apply|cancel&gt; [&lt;Berufsname&gt;]</td>
    <td>Stellt Informationen über den derzeitigen Beruf bereit und verwaltet diesen.</td>
    <td>/</td>
    <td>/</td>
    <td>%job apply Polizist:in<br>%job cancel</td>
  </tr>
  <tr>
    <td>%jobs</td>
    <td>Listet alle existierenden Berufe auf.</td>
    <td>/</td>
    <td>/</td>
    <td>%jobs</td>
  </tr>
  <tr>
    <td>%gamble [&lt;Einsatz|all&gt;]</td>
    <td>Verwettet den gesetzten virtuellen Geldbetrag, wodurch entweder ein Gewinn oder ein Verlust entsteht. Dieser macht einen zufälligen Anteil (mindestens die Hälfte) des Einsatzes aus</td>
    <td>5 s</td>
    <td>/</td>
    <td>%gamble 10</td>
  </tr>
  <tr>
    <td>%tictactoe</td>
    <td>Startet eine Runde Tic-Tac-Toe gegen den Bot und stellt unter Umständen einen Geldbetrag, XP und Sparks aus</td>
    <td>30 min</td>
    <td>/</td>
    <td>%tictactoe</td>
  </tr>
  <tr>
    <td>%duel &lt;@Erwähnung&gt; &lt;Betrag&gt;</td>
    <td>Fordert eine andere Person zu einem Duell heraus</td>
    <td>/ (erneut ab 00:00 Uhr nutzbar)</td>
    <td>%fight</td>
    <td>%duel @NeoGames4 1322</td>
  </tr>
  <tr>
    <td>%daily</td>
    <td>Löst das Privileg einer täglichen Belohnung – aus virtuellem Geld, XP und Sparks bestehend – ein</td>
    <td>/ (erneut ab 00:00 Uhr nutzbar)</td>
    <td>/</td>
    <td>%daily</td>
  </tr>
  <tr>
    <td>%inventory</td>
    <td>Zeigt alle Deine Gegenstände, sowie dessen Wert</td>
    <td>/</td>
    <td>/</td>
    <td>%inventory</td>
  </tr>
  <tr>
    <td>%sell &lt;Anzahl&gt; &lt;Gegenstand&gt;</td>
    <td>Verkauft eine gewisse Anzahl von Gegenständen für den entsprechenden Wert</td>
    <td>/</td>
    <td>/</td>
    <td>%sell 1 Bimsstein</td>
  </tr>
  <tr>
    <td>%offer &lt;Anzahl&gt; &lt;Gegenstand&gt; &lt;@Erwähnung&gt; &lt;Preis&gt;</td>
    <td>Bietet anderen bestimmte Gegenstände zu einem spezifischen Preis an</td>
    <td>/</td>
    <td>/</td>
    <td>%offer 1 Luftschwert @NeoGames4 1322</td>
  </tr>
  <tr>
    <td>%buy [&lt;Produkt&gt;]</td>
    <td>Öffnet den Shop beziehungsweise ermöglicht es, gewisse Produkte zu erwerben</td>
    <td>/</td>
    <td>%shop</td>
    <td>%buy Haustierkaffee<br>%shop</td>
  </tr>
  <tr>
    <td>%profile [&lt;@Erwähnung|ranking|manage&gt;]</td>
    <td>Gibt Informationen über ein Benutzerprofil wieder oder ermöglicht es, eines zu erstellen. Durch die Angabe von "ranking" kann eine serverweite Rangliste ausgegeben werden. Durch die Angabe von "manage" hingegen können das Konto und das zugehörige Profil verwaltet werden</td>
    <td>/</td>
    <td>%profil<br>%balance<br>%money</td>
    <td>%profile<br>%profile @NeoGames4<br>%profile ranking<br>%profile manage</td>
  </tr>
  <tr>
    <td>%skills</td>
    <td>Öffnet eine Übersicht über alle Fähigkeiten</td>
    <td>/</td>
    <td>/</td>
    <td>%skills</td>
  </tr>
  <tr>
    <td>%characters</td>
    <td>Zeigt eine Übersicht über alle Figuren</td>
    <td>/</td>
    <td>%figures<br>%figuren</td>
    <td>%characters</td>
  </tr>
  <tr>
    <td>%tictactoe bot</td>
    <td>Fordert den Bot in Tic-Tac-Toe entgegen XP heraus</td>
    <td>/ (nur für Pro-Mitglieder verfügbar)</td>
    <td>/</td>
    <td>%tictactoe bot</td>
  </tr>
  <tr>
    <td>%train</td>
    <td>Startet eine Trainingseinheit zum Gewinn von Sparks und XP</td>
    <td>5 min</td>
    <td>%training<br>%trainieren</td>
    <td>%train</td>
  </tr>
  <tr>
    <td>%setdescription &lt;Beschreibung&gt;</td>
    <td>Setzt die Profilbeschreibung</td>
    <td>/ (nur für Pro-Mitglieder verfügbar)</td>
    <td>/</td>
    <td>%setdescription Mein **[Twitter](https://twitter.com/NeoGames4)**</td>
  </tr>
  <tr>
    <td>%pet</td>
    <td>Zeigt Informationen zum Haustiersystem oder Haustier</td>
    <td>/</td>
    <td>%haustier</td>
    <td>%pet</td>
  </tr>
  <tr>
    <td>%pet feed</td>
    <td>Füttert das Haustier</td>
    <td>/</td>
    <td>%pet füttern<br>%haustier füttern</td>
    <td>%pet feed</td>
  </tr>
  <tr>
    <td>%pet play</td>
    <td>Spielt mit dem Haustier</td>
    <td>/</td>
    <td>%pet spielen</td>
    <td>%pet play</td>
  </tr>
  <tr>
    <td>%pet train</td>
    <td>Trainiert das Haustier</td>
    <td>/</td>
    <td>%pet trainieren</td>
    <td>%pet train</td>
  </tr>
  <tr>
    <td>%pet duel &lt;@Erwähnung&gt; &lt;Betrag&gt;</td>
    <td>Ermöglicht es, gegen andere Benutzer anzutreten und Geld zu verdienen (es kann auch um negative Beträge gespielt werden [falls der eigentlich überlegene Gegner nicht aufpasst ;)])</td>
    <td>/</td>
    <td>%pet fight</td>
    <td>%pet duel @NeoGames4 100</td>
  </tr>
  <tr>
    <td>%pet buy [&lt;Tierart&gt;] [&lt;Name&gt;]</td>
    <td>Öffnet eine Kaufübersicht beziehungsweise kauft ein Haustier</td>
    <td>/</td>
    <td>/</td>
    <td>%pet buy<br>%pet buy Luftbison Naga</td>
  </tr>
  <tr>
    <td>%pet manage</td>
    <td>Verwaltet ein Haustier</td>
    <td>/</td>
    <td>%pet verwalten</td>
    <td>%pet manage</td>
  </tr>
  <tr>
    <td>%pet sell</td>
    <td>Verkauft das Haustier für einen bestimmten Wert (siehe `%pet manage`, Bestätigung erforderlich)</td>
    <td>/</td>
    <td>%pet verkaufen</td>
    <td>%pet sell</td>
  </tr>
  <tr>
    <td>%pet search</td>
    <td>Sucht das Haustier, nachdem es nach 30 tägiger Inaktivität weg gelaufen ist (siehe `%pet` für den zuzahlenden Geldbetrag)</td>
    <td>/</td>
    <td>/</td>
    <td>%pet search</td>
  </tr>
</tbody>
</table>
</html>

## Shortcuts
* `.lesenswert`
* `.exzellent`
* `.ansprechend`
* `.<Seite>`
* `.?`
<br>Siehe [[Shortcuts]]

# Benachrichtigungen
* AdM-Benachrichtigung
* AdM-Wahlbenachrichtigung
* Letzte Änderungen-Benachrichtigung
<br>Siehe [[Benachrichtigungen]]

# Sonstiges
* Artikel-Hyperlink-Einbettung ([[Artikel-Hyperlink-Einbettung]])
* Verifizierungssystem ([[Verifikationssystem]])