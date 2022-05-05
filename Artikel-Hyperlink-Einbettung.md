Durch diese Funktion wandelt der Bot automatisch Artikel-Erwähnungen wie "`[[Aang]]`" in sogenannte [Hyperlinks](https://de.wikipedia.org/wiki/Hyperlink) um, über welche der/die Leser*in per Linksklick direkt auf den erwähnten Artikel gelangen kann.<br>
Erwähnungen wie `[[Avatar Aang|Aang]]` werden bislang nicht unterstützt.
# Aktivierung
Standardmäßig ist die Funktion deaktiviert und kann in den Einstellungen (siehe `%settings`) auf der entsprechenden Seite über den "Aktivieren"-Button aktiviert werden. **Wichtig:** Damit die Funktion letzten Endes auch verfügbar ist, wird die Berechtigung "WebHooks verwalten" (Manage Webhooks) und "Nachrichten verwalten" (Manage Messages) vorausgesetzt.
# Funktion im Detail
Ist die Funktion aktiviert, so durchsucht der Bot beim Erhalt einer Nachricht nach Artikel-Erwähnungen mit dem folgenden Muster: `[[Artikel]]` (Regular Expression: ~`\[\[a-zA-Z0-9-]+\]\]`). Der dort gegebene Text wird dem Ende der Artikel-Standard-URL (`https://avatar.fandom.com/de/wiki/`) beigefügt. Die ursprüngliche Nachricht wird gelöscht und durch ein WebHook im Namen des Benutzers oder der Benutzerin erneut gesendet, nur wird dort die Erwähnung durch eben diesen Link in den Text eingebunden.
# Trotz Aktivierung passiert bei Erwähnungen nichts
In Falle dessen siehe Dich bitte [[hier|Hilfe]] um oder melde Dich auf dem [[Testserver|Allgemeines]].