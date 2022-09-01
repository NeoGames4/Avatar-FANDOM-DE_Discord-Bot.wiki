Das Currency- und Pet-System ("Währungs- und Haustiersystem") umfasst zwei große zusammenhängende Systeme, die es ermöglichen, virtuell Geld (durch beispielsweise Minispiele) zu verdienen, Figuren zu sammeln, Gegenstände zu verkaufen, Level aufzusteigen um weitere Fähigkeiten zu freizuschalten, ein Haustier zu besitzen und sich um dieses zu kümmern.<br>
Für den Großteil der Funktionen ist ein Konto erforderlich, welches durch `%profile` erstellt werden kann.

# Geld verdienen
Für viele Aktionen wird virtuelles Geld (im Häufigen auch nur "Geld") benötigt. Dieses wird in '`❂`' gezählt (einfachkeitshalber "Münzen").
## Arbeiten
**Achtung: Seit der Version 1.0.836 ist dieser Eintrag veraltet und kann Unstimmigkeiten beinhalten.**<br>
`%work` ist eine der gängigsten Methoden Geld zu verdienen. Der Befehl ist einmal die Stunde nutzbar und kann je nach Level 50 ❂ bis 1490 ❂ zurückgeben (der Geldbetrag ist proportional zum Level, Benutzer\*innen des ersten Levels können höchstens 210 ❂ erreichen). Zudem können 10 bis 50 XP und mit 30 prozentiger Wahrscheinlichkeit verschiedene Gegenstände gewonnen werden.<br>
Um ausreichend gut zu arbeiten und die Gewinne zu erhalten muss ein\*e Charakter*in oder ein Organisationstitel aus der Avatar-Welt entschlüsselt werden.
## Minispiele
### Tic-Tac-Toe
Bislang gibt es drei verschiedene Versionen von Tic-Tac-Toe: `%tictactoe`, `%tictactoe <@Erwähnung>` und `%tictactoe bot`.<br>
Durch Erstere (oder auch `%tictactoe @Avatar Fandom DE`) kann der Bot in Tic-Tac-Toe herausgefordert werden. Durch einen Sieg ist ein Preis von bis zu 500 ❂, ~5 Sparks und 55 XP möglich. Der Befehl kann einmal alle 30 Minuten verwendet werden.<br>
Durch `%tictactoe <@Erwähnung>` hingegen können andere Benutzer\*innen in Tic-Tac-Toe herausgefordert werden. Für diese Funktion ist von beiden Parteien kein Konto erforderlich. Ebenso können allerdings auch keine Gewinne erzielt werden.<br>
`%tictactoe bot` ist nur für Pro-Mitglieder verfügbar und ermöglicht ihnen, ohne Cool-Down gegen den Bot in Tic-Tac-Toe anzutreten. Es können allerdings nur 15 bis 25 XP verdient werden.
## Duelle
Durch den Bot können verschiedene Duelle durchgeführt werden. Dabei können entweder andere Personen direkt, oder deren Haustiere herausgefordert werden.
### Haustierduelle
Andere Haustiere herauszufordern ist durch `%pet duel <@Erwähnung> <Betrag>` möglich. Dabei wird für beide Parteien jeweils die Punktzahl P = Haustier-Level \* Leben \* (Hunger + Müdigkeit) / 20 errechnet. Aus dieser wird dann eine Siegeswahrscheinlichkeit gebildet und das Siegerhaustier ermittelt. Falls die Siegeswahrscheinlichkeit des Gewinners oder der Gewinnerin unter 30 % lag, erhält diese\*r noch einen XP-Bonus.  
Das Haustier des Gewinners oder der Gewinnerin verliert nach dem Duell ein Leben. Das Haustier der verlierenden Person hingegen an vier Leben. Beide Haustiere verlieren außerdem einen Müdigkeitspunkt.
### Duelle durch %duel
Über `%duel <@Erwähnung> <Betrag>` können auch andere Personen direkt herausgefordert werden. Sollte die gegnerische Partei die Anfrage akzeptieren, so wird das Duell eröffnet und eine zufällige Person der beiden kann zwischen verschiedenen Optionen wählen. Diese Optionen beruhen auf erlernten Fähigkeiten (siehe unten). Wählt die Person am Zug beispielsweise eine Fähigkeit zum Angriff aus, so steigt das Schadenskonto der gegnerischen Person um den entsprechenden Betrag. Um den Betrag auf das Konto zu übermitteln muss die Person mehrere Buttons in einer vorgegebenen Reihenfolge drücken.<br>Nach einem Angriff ist mit einer 80 prozentigen Wahrscheinlichkeit die gegnerische Person am Zug. Auch diese kann nun zwischen ihren Fähigkeiten wählen. Falls sie sich für eine Abwehr entscheidet, muss auch diese erstmal durch die Reihenfolgewiedergabe erfolgreich durchgeführt werden. Daraufhin werden die entsprechenden Schadenspunkte von ihrem Schadenskonto abgezogen und erst danach wird der übrige Schaden berechnet. Mit einer Wahrscheinlichkeit von 60 % ist die Person dann erneut am Zug.  
Neben Angriffs- und Abwehrfähigkeiten gibt es noch Fähigkeiten zur Regeneration und Super-Attacken. Für Erstere werden nach erfolgreichem Abschluss der Reihenfolgewiedergabe die gegebenen Lebenspunkte lediglich (aber sofort) den Leben hinzu berechnet. Um eine Super-Attacke auszuführen wird im Austausch 1 SP verwendet.<br>
Nach einer Inaktivität von 60 Sekunden kann die wartende Person das Duell per Knopfdruck beenden und den Gewinn allein für sich beanspruchen. Ansonsten gewinnt die Person, die es schafft, ihre\*n Gegner\*in auf null Leben zu bringen.
## Gegenstände verkaufen
### An den Bot
Um einen Gegenstand an den Bot zu verkaufen, kann `%sell <Anzahl> <Gegenstand>` verwendet werden. Dadurch werden entsprechend viele Exemplare des gegebenen Gegenstandes für den gelisteten Wert im `%inventory`-Menü an den Bot verkauft.
### An andere Personen
Durch `%offer <Anzahl> <Gegenstand> <@Erwähnung> <Preis>` können anderen Personen Angebote unterbreitet werden. Die andere Person kann das Angebot innerhalb von 120 Sekunden entweder annehmen oder ablehnen. Die bietende Person kann bis dahin das Angebot zurücknehmen.
## Tägliche Belohnung
Durch den `%daily`-Befehl ist es möglich, eine tägliche Belohnung einzusammeln. Diese wird täglich ab 00:00 Uhr CEST freigeschaltet und kann genau einmal abgerufen werden. Sie umfasst 450 ❂, sowie sämtliche Boni. Pro Level werden 20 ❂ mehr gutgeschrieben (bereits ausgehend von Level 1).  
Durch eine Pro-Mitgliedschaft wird die Hälfte dieses Betrages noch einmal hinzu addiert. Falls man die tägliche Belohnung mehrere Tage in Folge kassiert, wird ein Streak gewertet, welcher der Anzahl der Tage entspricht. Mit einem Limit von maximal 1000 ❂ werden pro Streak-Punkt 20 ❂ mehr berechnet. Wird ein Tag ausgesetzt startet der Streak wieder bei 0. Es ist demnach möglich, bis zu 1975 ❂ täglich einzunehmen (ab Level 10, einem Streak von 50 Tagen und mit einer Pro-Mitgliedschaft).<br>
Neben virtuellen Geldgewinnen werden konsequent 50 XP und mit einer Wahrscheinlichkeit von 50 % ein zufälliger Gegenstand gutgeschrieben. Der Wert dieses Gegenstandes hängt jedoch von einer Pro-Mitgliedschaft ab. (Pro-Mitglieder erhalten nur Gegenstände im Wert von über 100 ❂. Außerdem können sie [anders als Nicht-Pro-Mitglieder] auch ultra-seltene Gegenstände gewinnen.)

# Geld ausgeben
## Shop
Durch `%shop` (oder auch `%buy`) kann ein dreiseitiges Shop-Menü geöffnet werden. Bei jedem Kauf (`%buy <Gegenstand>`) wird ein XP-Betrag (1 bis 20) in Abhängigkeit zum Kaufwert zurückgegeben. Die Wahrscheinlichkeit für einen weiteren zufälligen Gegenstand beträgt 10 %. Der Shop umfasst mehrere Bereiche:
### Boxen
Es gibt zwei verschiedene Box-Typen: Lootboxen und Spark-Boxen. Erstere beinhalten Gegenstände. Es gibt gewöhnliche, seltene und ultra-seltene Lootboxen. Gewöhnliche enthalten dem entsprechend auch nur gewöhnliche Gegenstände, während seltene Lootboxen seltene Gegenstände beinhalten (und so weiter).  
Der Wert von…
- gewöhnlichen Gegenständen: 0 ❂ bis 100 ❂ (Lootbox-Preis: 32 ❂)
- seltenen Gegenständen: 100.01 ❂ bis 875 ❂ (Lootbox-Preis: 275 ❂)
- ultra-seltene Gegenstände: ab 875.01 ❂ (Lootbox-Preis: 3100 ❂)<br>
Spark-Boxen andererseits beinhalten Sparks (siehe unten unter "Fähigkeiten"). Die kleine Spark-Box kostet 850 ❂ und kann ~7 Sparks enthalten. Die große Spark-Box kostet 1500 ❂ und enthält ~20 Sparks. (Die tatsächlichen Werte können teilweise stark von den ungefähren Mittelwerten abweichen.)
### Figuren
Auf der zweiten Seite sind 23 Figuren aus der Avatar-Welt aufgelistet (davon vier nur für Pro-Mitglieder erhältlich). Diese Figuren können gesammelt und im `%figures`-Menü gelistet und ausgewählt werden. Der Wert der Figuren variiert und reicht von 15000 ❂ bis hin zu 50000 ❂. Es handelt sich demnach um eher teure Sammelexemplare.  
Sie können außerdem im `%profile`-Profil dargestellt, in Tic-Tac-Toe als Spielfigur und im Duell gegen andere Personen als Avatar verwendet werden. (Auch für künftige Minispielen sind sie als Avatare geplant.)
### Haustiere
Auf der dritten Seite werden Haustiernamenänderungstickets (400 ❂) und Haustierkaffee (550 ❂) angeboten. Durch das Haustiernamenänderungsticket kann der Haustiername nachträglich geändert werden. Der Haustierkaffee hingegen füllt die Müdigkeitspunkte des Haustieres auf. Beide Angebote werden sofort verwendet. (Zudem ist der Besitz eines Haustieres erforderlich.)  
(Für weitere Informationen zu Haustieren, siehe "Haustiere" [unten].)
### Angebot des Tages
Das Angebot des Tages ist ein täglich variierender (zufälliger) Gegenstand, welcher von Dock, Xu oder Bushi (so genau ist das nicht bekannt) verkauft wird. Es ändert sich stets um 00:00 Uhr CEST. Je teurer der Gegenstand, desto unwahrscheinlicher ist das Angebot.
## Duelle
(Siehe Duelle unter "Geld verdienen".)
## Glücksspiel
Alle fünf Sekunden können durch `%gamble <Betrag>` 5 ❂ bis 5000 ❂ in ein Glücksspiel investiert werden. Dabei wird ein Anteil von 50 % bis 100 % der gesetzten Münzen entweder gewonnen oder verloren. Dazu werden 5 bis 20 XP verdient und es kann auch hier ein zufälliger Gegenstand (mit einer Wahrscheinlichkeit von 15 %) gewonnen werden.

# Level
Über den Bot verteilt ist es möglich XP ("Experience Points", "Erfahrungspunkte") zu sammeln. Durch diese ist es möglich, Level aufzusteigen. In höheren Leveln (bis Level 10) können höhere Gewinne durch `%work` und `%daily` erzielt werden. Zudem wird das maximale SP-Budget angehoben, sodass stärkere Fähigkeiten erlernt werden können.  
Bei jedem Levelaufstieg erhält man einen zufälligen Gegenstand. Die zu erreichenden XP für einen Levelaufstieg unterscheiden sich je nach Level und können (wie auch der XP-Stand) im `%profile`-Menü eingesehen werden.

# Gegenstände
Alle der 42 verschiedenen Gegenstände können werden in drei Bereiche unterteilt: Gewöhnliche Gegenstände, seltene Gegenstände und ultra-seltene Gegenstände. Wie bereits zuvor erwähnt, funktioniert die Unterteilung wie folgt:
Der Wert von…
- gewöhnlichen Gegenständen beträgt 0 ❂ bis 100 ❂.
- seltenen Gegenständen beträgt 100.01 ❂ bis 875 ❂.
- ultra-seltene Gegenstände beträgt mindestens 875.01 ❂.<br>
Gegenstände können durch sämtliche Befehle nebenbei, aber auch durch Levelaufstiege und im Shop gewonnen werden. Durch Befehle wie `%sell` und `%offer` hingegen können sie verkauft werden. (Siehe oben unter "Geld verdienen" und "Geld ausgeben".)  
Um alle besessenen Gegenstände einzusehen, verwende `%inventory`.

# Ranking
Es gibt drei verschiedene (serverweite) Rankings, welche durch `%profile ranking` abgerufen werden können.  
Das erste beschränkt sich auf die Summe aller XP. Dabei werden auch alle verdienten XP berechnet, die in früheren Leveln verdient werden. Aufgrund dessen, dass selbst nach dem Erreichen des höchsten Levels (10) noch beliebig viele XP gesammelt werden können, existiert kein maximaler Wert und es ist immer möglich, im Ranking aufzusteigen.  
Das zweite Ranking richtet sich nach dem besessenem Geld. Dort wird lediglich der entsprechende Kontostand in Münzen verglichen.  
Das dritte Ranking orientiert sich am Besitz. Dazu werden die Werte aller besessenen Gegenstände und Figuren zusammen addiert und verglichen. Besessenes Geld stattdessen wird nicht berücksichtigt.

# Fähigkeiten
## Skillpoints und Sparks
## Wasser
## Erde
## Feuer
## Luft

# Haustiere