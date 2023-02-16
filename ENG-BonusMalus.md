# What is a Boni/Mali
A bonus or malus is a numeric value, which is applied additive, substrative, multiplicative or divdative to an already existing numeric value. In the plugin BMC a distinction is made between additive and multiplicative values, because additive values can also be negative and multiplicative values can be smaller than 1.0, so the other 2 basic arithmetic operations can also be covered. BMC is strictly speaking a central place, where all Boni/Mali are stored around then, with a query on the supplied basic value can be applied. The result then gives the final value. Use cases can be the number of homes or a decrease/increase of any taxes etc.. Almost anything that can be recorded numerically can be recorded with BMC and thus also changed.

# How to register a Boni/Mali
To register/create a bonus/malus is only possible via the [Interface BonusMalus](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/bonusmalus/BonusMalus.java) in the IFH connection.
There is the method:
```
public boolean register(String bonusMalusName, String displayBonusMalusName, 
boolean isBooleanBonusMalus, bonusMalusType bonusMalusType, String...bonusMalusExplanation)

@param bonusMalusName, is the internal name of the BonusMalus. 
  It is best to build it up like this 'pluginname.toLowerCase():<The actual bonus/malus name>'

@param displayBonusMalusName, is the text which will be displayed in the chat. 
  This can also consist of a small sentence if one word is not enough.

@param isBooleanBonusMalus, defines if the bonus/penalty to be registered is a truth value.
  This is interesting, if you have bonus/malus, which must only output "Yes/No". E.g. to allow certain commands etc.

@param bonusMalusType, defines in which direction the registering value is positive or negative.
  Ex. For homes it is always positive to have more of them. Therefore BonusMalusType.UP (So positive upwards).
  On the other hand, it is always positive to pay less taxes. Therefore BonusMalusType.DOWN (So positive downwards)

@param String...bonusMalusExplanation, are several sentences and lines to explain the bonus/malus.
```
Diese Methode registriert von externen Plugins ihre Bonus/Malus.

# Add a Bonus/Malus
There are two ways to add a bonus/penalty to a player. Once again via the [Interface BonusMalus](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/bonusmalus/BonusMalus.java) in the IFH connection or via the BMC command.<br>
Here a short note: If a value counts as a bonus or as a malus, you have to think in which direction the value has a positive influence on the player.
Bsp. With Homes, it's always positive to have more of them. Therefore BonusMalusType.UP (So positive upwards). So in this example means that all additive values above 0 are positive. All below 0 are negative. For multiplicative values, everything above 1.0 is positive and everything below 1.0 is negative.<br>
On the other hand, it is always positive to pay less taxes. Therefore BonusMalusType.DOWN (So positive downwards). So in this example it means that all additive values above 0 are negative. All below 0 are positive. For multiplicative values, everything above 1.0 is negative and everything below 1.0 is positive.

## Via Interface
In the interface there are 2 methods to add a bonus/penalty to a player.<br>
One method adds an additive and the other a multiplicative bonus/penalty.
```
public void addAdditionFactor(UUID uuid, String bonusMalusName, double value, String reason, String displayReason,
			String server, String world, Long duration);

public void addMultiplicationFactor(UUID uuid, String bonusMalusName, double value, String internReason, String displayReason,
			String server, String world, Long duration);

@param uuid, is the UUID of the player.

@param bonusMalusName, is the bonus/malus internal name.

@param value, is the value to add or multiply to the player. (Depending on the method used).

@param internReason, is a word or phrase which is used internally to determine why the player got this value.
  Dieser sollte sehr einzigartig sein und sich durch gewisse Wiederholungen einfach zu unterscheiden um was es sich handelt.
  For example: quest:kill_npc_y or other.

@param displayReason, is a word or phrase which is used for better display in chat etc.
  E.g: You have killed the nasty villain Y.

@param server, is a variable you can set if you want this value to be active only on a specific server.
  However, this variable must also be set if you specify the variable "world".

@param world, is a variable that you can set if you want this value to be active only on a specific world.

@param duration, is a number that defines how long the value should be active. If this variable is zero or the value behind it is less than 1,
  then this value is defined as permanent value.
```

## Via Command
To get a Boni/Mali via a command, there is the supplied command from BMC. This is console-compatible, so it can also be executed by other plugins.
```
/bmc add <BonusMalus> <Spieler> <global/server:servername/world:servername:weltname> <Wert> <ADDITION/MULTIPLICATION> <0/dd-HH:mm> <Grund...>

<BonusMalus> describes the internal name under which the actual bonuses/mali are then noted.

<Player> is the player who gets the bonus/malus. The player does not have to be online. But he must have played on the player before.

<global/server:servername/world:servername:worldname> describes under which "location" the bonus/mali is stored. 
  It should be noted that all always apply all global value. Server applies only if you are on the server. 
  And with the world applies only if one is on the server and the respective world. All values are of course calculated together that fit. 
  This means that the command must contain either <global>, <server:servername> or <world:servername:worldname>. 
  Thereby the servernames and worldnames of course should be replaced by the actual names.

<value> is the actual numeric value. It should be noted, should this be a multiplicative value, anything ABOVE 1.0, is an increasing value. 
  Meaning, should you imagine something like +10%, that is the value 1.1, not 0.1!

<ADDITION/MULTIPLICATION> sets which mathematical operation it is.

<0/dd-HH:mm> defines, with value 0 if it is a permanent bonus/mali or with the format how long the value will last. 
  As an example 365-00:00 is exactly 1 year.

<internreason> defines in one word why the player received the bonus/mali. Keep in mind that this reason is for everything internal. 
  For example, if you want to delete this bonus/mali again.

<Reason...> defines why the player received this bonus/mali. This text of several words is the reason displayed later. Can also contain colors.
```