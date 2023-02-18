# Was ist ein Boni/Mali
Ein Bonus oder Malus ist ein numerischer Wert, welcher additiv, substrativ, multiplikativ oder divdierend auf einen bereits vorhandenen numerischen Wert angewendet wird. In dem Plugin BMC wird vorallem zwischen additiven und multiplikativen Werten unterschieden, da additive Werte auch negativ sein können und multiplikative Werte kleiner als 1.0 sein können, kann man dadurch die anderen 2 Grundrechenarten ebenfalls abdecken. BMC ist streng genommen ein zentraler Ort, wo alle Boni/Mali abgelegt werden um dann, bei einer Abfrage auf den mitgelieferten Grundwert angewendet werden kann. Das Resultat ergibt dann den Endwert. Anwendungsfälle können die Anzahl von Homes sein oder eine Senkung/Erhöhung irgendwelcher Steuern etc. Quasi alles, was sich numerisch erfassen lässt, kann mit BMC erfasst und somit auch verändert werden.

# Wie registriert man einen Boni/Mali
Um einen Bonus/Malus zu registrieren/erstellen geht nur über die das [Interface BonusMalus](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/bonusmalus/BonusMalus.java) in der IFH-Anbindung.
Dort gibt es die Methode:
```
public boolean register(String bonusMalusName, String displayBonusMalusName, 
boolean isBooleanBonusMalus, BonusMalusType bonusMalusType, String...bonusMalusExplanation)

@param bonusMalusName, ist der interne Name des BonusMalus. 
  Am besten ist es den so aufzubauen 'pluginname.toLowerCase():<Der eigentliche Bonus/Malus Name>'

@param displayBonusMalusName, ist der Text, welcher im Chat angezeigt wird. 
  Dieser kann auch aus einem kleinen Satz bestehen, wenn ein Wort nicht reicht.

@param isBooleanBonusMalus, definiert ob der zu registierende Bonus/Malus ein Wahrheitswert ist.
  Das ist dann interressant, wenn man Bonus/Malus hat, welche nur "Ja/Nein" ausgeben müssen. Bspw. um bestimmte Befehle zu erlauben etc.

@param bonusMalusType, definiert in welche Richtung der registrierende Wert positiv oder negativ ausfällt.
  Bsp. Bei Homes ist es immer positiv mehr davon zu haben. Deshalb BonusMalusType.UP (Also positiv nach oben)
  Dagegen ist es immer positiv weniger Steuern zu zahlen. Deshalb BonusMalusType.DOWN (Also positiv nach unten)

@param String...bonusMalusExplanation, sind mehrere Sätze und Zeilen zum erklären des Bonus/Malus.
```
Diese Methode registriert von externen Plugins ihre Bonus/Malus.

# Hinzufügen eines Bonus/Malus
Um einen Bonus/Malus einem Spieler hinzuzufügen gibt es zwei Wege. Einmal wieder über das[Interface BonusMalus](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/bonusmalus/BonusMalus.java) in der IFH-Anbindung oder über dem BMC Befehl.<br>
Hier noch kurz eine Anmerkung: Ob ein Wert als Bonus oder als Malus zählt, muss man sich vorstellen, in welche Richtung der Wert einen positiven Einfluss auf den Spieler hat.<br>
Bsp. Bei Homes ist es immer positiv mehr davon zu haben. Deshalb BonusMalusType.UP (Also positiv nach oben). Heißt also in diesem Beispiel dass alle additiven Werte über 0 sind positiv. Alle unter 0 sind negativ. Bei multiplikative Werte sind alles über 1.0 positiv und alles unter 1.0 negativ.<br>
Dagegen ist es immer positiv weniger Steuern zu zahlen. Deshalb BonusMalusType.DOWN (Also positiv nach unten). Heißt also in diesem Beispiel dass alle additiven Werte über 0 sind negativ. Alle unter 0 sind positiv. Bei multiplikative Werte sind alles über 1.0 negativ und alles unter 1.0 positiv.

## Via Interface
Im Interface gibt es 2 Methoden um eine Bonus/Malus einem Spieler hinzufügen.<br>
Die eine Methode fügt einen additiven und die andere einen multiplikativen Bonus/Malus hinzu.
```
public void addAdditionFactor(UUID uuid, String bonusMalusName,	double value, String reason, String displayReason,
			String server, String world, Long duration);

public void addMultiplicationFactor(UUID uuid, String bonusMalusName, double value, String internReason, String displayReason,
			String server, String world, Long duration);

@param uuid, ist die UUID des Spielers.

@param bonusMalusName, ist der Bonus/Malus interne Name.

@param value, ist der Wert welchem den Spieler additiv oder multiplikativ hinzugefügt werden soll. (Je nach genutzer Methode).

@param internReason, ist ein Wort oder Satz, welcher intern genutzt wird um zu determinieren, warum der Spieler diesen Wert bekommen hat.
  Dieser sollte sehr einzigartig sein und sich durch gewisse Wiederholungen einfach zu unterscheiden um was es sich handelt.
  Bspw.: quest:kill_npc_y oder anderes.

@param displayReason, ist ein Wort oder Satz, welcher zu besseren Anzeige im Chat etc. genutzt wird.
  Bspw: Du hast den fiesen Schuft Y ausgeschaltet.

@param server, ist eine Variable, die man setzten kann, wenn man möchte, dass dieser Wert nur auf einem bestimmen Server aktiv ist.
  Diese Variable muss aber auch gesetzt werden, wenn man die Variable "world" angibt.

@param world, ist eine Variable, die man setzten kann, wenn man möchte, dass dieser Wert nur auf einer speziellen Welt aktiv ist.

@param duration, ist eine Zahl, welche definiert wie lange der Wert aktiv sein soll. Ist diese Variable null oder der Wert dahinter kleiner als 1,
  dann wird dieser Wert als permanenter Wert definiert.
```

## Via Command
Um einen Boni/Mali über einen Befehl zu erhalten gibt es den mitgelieferten Befehl von BMC. Dieser ist konsolenfähig, somit auch von anderen Plugins ausführbar.
```
/bmc add <BonusMalus> <Spieler> <global/server:servername/world:servername:weltname> <Wert> <ADDITION/MULTIPLICATION> <0/dd-HH:mm> <Grund...>

<BonusMalus> beschreibt den internen Namen, unter den die eigentlichen Boni/Mali dann vermerkt sind.

<Spieler> ist der Spieler, welcher der Boni/Mali bekommt. Der Spieler muss nicht online sein. 
  Er muss aber auf dem Spieler schon mal gespielt haben.

<global/server:servername/world:servername:weltname> beschreibt unter welchem "Ort" der Boni/Mali gespeichert ist. 
  Anzumerken sei, dass alle immer alle globalen Wert gelten. Server gelten nur, wenn man auf dem Server sich befindet. 
  Und bei der world gilt nur, wenn man sich auf dem Server und der jeweiligen Welt befindet. 
  Alle Werte werden natürlich zusammen gerechnet die gepasst haben. Heißt bei dem Befehl muss entweder <global>, 
  <server:servername> oder <world:servername:weltname> stehen. 
  Dabei die servernamen und weltennamen natürlich sollten durch die eigentlichen Namen ersetzt werden.

<Wert> ist der eigentliche numerische Wert. 
  Dabei sei anzumerken, sollte es sich um einen multiplikativen Wert handeln, so ist alles ÜBER 1.0, ein sich erhöhender Wert. 
  Bedeutet, sollte man sowas wie +10% sich vorstellen, ist das der Wert 1.1, nicht 0.1!

<ADDITION/MULTIPLICATION> setzt um welche Mathematische Operation es sich handelt.

<0/dd-HH:mm> definiert, mit Wert 0 ob es ein permanenter Boni/Mali ist oder mit dem Format wielange der Wert noch hält. 
  Als Beispiel 365-00:00 ist genau 1 Jahr.

<internreason> definiert in einem Wort, warum der Spieler den Boni/Mali erhalten hat. 
  Bedenkt, dass dieser Grund für alles Interne gedacht ist. Bspw. wenn man diesen Boni/Mali wieder löschen möchte.

<Grund...> definiert, warum der Spieler diesen Boni/Mali erhalten hat. 
  Dieser Text aus mehreren Wörter ist der später dargestellte Grund. Kann auch Farben enthalten.
```