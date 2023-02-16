# Vorwort
Alle Befehle und Befehlszugehörigen Permissions sind änderbar! Alles was folgt sind die Standarteinstellungen!<br>
<b>Tipp: Falls für eine Permissiongruppe nur jeweils eine Permission vergeben werden soll, um alles etwas einfacher zu machen, kann man in commands.yml bei allen Befehlen diese einsetzten. So sparrt man sich Arbeit. Einfach die Yaml dann auf die anderen Server rüberziehen.</b>

# Bedeutung von Zeichen
Bei Befehlen werden immer Zeichen eingesetzt um Zustände zu beschreiben. Hier folgt deswegen eine Liste zum Verständnis.
* [] = Argument ist optional
* <> = Argument muss eingesetzt sein
* [<> <> []] = Argumentenreihe ist optional, jedoch falls genutzt sind Argument 1 und 2 pflicht, Argument 3 ist weiterhin optional
* <[] &lt;&gt;> [] [] = Argumentenreige ist Plicht, jedoch bei einer Angabe von 2 Argumenten, ist das 1 Argument nicht mehr optional.
* Seitenzahlen fangen immer bei 0 an.

# Befehle
|Benutzung|Beschreibung|
|---------|---------|
|/bmc|InfoBefehl für alle Befehle des BMC Plugins, welche man selbst die Permission für hat.|
|/bmc add &lt;BonusMalus&gt; &lt;Spieler&gt; &lt;global/server:servername/world:servername:weltname&gt; &lt;Wert&gt; &lt;ADDITION/MULTIPLICATION&gt; &lt;0/dd-HH:mm&gt; &lt;Interner Grund&gt; &lt;Grund...&gt;|Fügt dem angegeben Spieler einen Bonus/Malus hinzu.|
|/bmc boni [Seite] [Spielername] [global/server/world]|Listet alle aktiven Boni/Mali des Spielers mit Hovererklärung auf.|
|/bmc registered [Seite]|Listet alle Pluginbasierende registrierte Boni/Mali auf.|
|/bmc remove &lt;BonusMalus&gt;&lt;Spieler&gt; &lt;Interner Grund&gt;|Entfernt dem angegeben Spieler einen Bonus/Malus.|