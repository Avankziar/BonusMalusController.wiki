# How to register a Boni/Mali
Um einen Bonus/Malus zu registrieren/erstellen geht nur über die das Interface BonusMalus in der IFH-Anbindung.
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

## Register via Command
Um einen 