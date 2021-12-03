Durch diese Funktion wandelt der Bot automatisch Artikel-Erwähnungen wie "`[[Aang]]`" in sogenannte [Hyperlinks](https://de.wikipedia.org/wiki/Hyperlink) um, durch welche der/die Leser*in per Linksklick direkt auf den erwähnten Artikel gelangen kann.<br>
Erwähnungen wie `[[Avatar Aang|Aang]]` werden bislang nicht unterstützt.
# Aktivierung
Standardmäßig ist die Funktion deaktiviert und kann in den Einstellungen mit `%settings article-embeds on` aktiviert werden. **Wichtig:** Damit die Funktion letzten Endes auch verfügbar ist, wird die Berechtigung "WebHooks verwalten" (Manage Webhooks) vorausgesetzt.
# Funktion im Detail
Ist die Funktion aktiviert, so durchsucht der Bot beim Erhalt einer Nachricht nach Artikel-Erwähnungen mit dem folgenden Muster: `[[Artikel]]` (Regular Expression: ~`\[\[a-zA-Z0-9-]+\]\]`). Der dort gegebene Text wird dem Ende der Artikel-Standard-URL (`https://avatar.fandom.com/de/wiki/`) beigefügt. Die ursprüngliche Nachricht wird gelöscht und durch ein WebHook im Namen des Benutzers erneut gesendet, nur wird dort die Erwähnung durch eben diesen Link in den Text eingebunden.
# Trotz Aktivierung passiert bei Erwähnungen nichts
In dem Fall siehe Dich bitte [[hier|Hilfe]] um.