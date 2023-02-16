# Foreword
All commands and associated permissions are changeable! Everything that follows are the default settings!<br>
<b>Tip: If for a permission group only one permission should be assigned, in order to make everything somewhat simpler, one can set in commands.yml with all commands these. So sparrt man sich Arbeit. Just drag the yml to the other servers.</b>

# Character meaning
Commands always use characters to describe states. Therefore here follows a list for understanding.
* [] = argument is optional
* <> = argument must be used
* [<> <> []] = argument series is optional, but if used, argument 1 and 2 are mandatory, argument 3 is still optional
* <[] &lt;&gt;> [] [] = Argumentenreige ist Plicht, jedoch bei einer Angabe von 2 Argumenten, ist das 1 Argument nicht mehr optional.
* Page numbers always start at 0.

# Commands
|Use|Description|
|---------|---------|
|/bmc|InfoCommand for all commands of the BMC plugin, which you have the permission for.|
|/bmc add &lt;BonusMalus&gt; &lt;Player&gt; &lt;global/server:servername/world:servername:weltname&gt; &lt;Value&gt; &lt;ADDITION/MULTIPLICATION&gt; &lt;0/dd-HH:mm&gt; &lt;Internal reason&gt; &lt;Reason...&gt;|Adds a bonus/malus to the given player.|
|/bmc boni [page] [player name] [global/server/world]|Lists all active boni/mali of the player with hover explanation.|
|/bmc registered [page]|Lists all plugin based registered boni/mali.|
|/bmc remove &lt;BonusMalus&gt;&lt;Player&gt; &lt;Internal reason&gt;|Removes a bonus/malus from the specified player.|