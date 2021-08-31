# Zuständigkeit
AI-Player und alle nötigen Anpassungen

Hauptbereich:
[2048\Controller\src\AI\\.](https://github.com/FelixWochele/2048/tree/master/Controller/src/AI)

Weitere Anpassungen fanden im GameController, MenueView, ModusMenueView und GameView statt. Diese waren notwendig, um Züge zu simulieren, welche das aktuelle Spielfeld nicht beeinträchtigen. 

# Theorie
Zur Lösung des Spiels soll ein Monte-Carlo-Algorithmus verwendet werden. 
Es handelt sich dabei um einen nicht-deterministischen Algorithmus, für den vor allem das "Gesetz der großen Zahlen" eine Grundlage bildet. 
Konkret wird bei jedem Zug unterschieden zwischen vier möglichen Richtungen: "UP", "DOWN", "LEFT", "RIGHT". 
Der Algorithmus geht folgendermaßen vor:
1. Kopieren des Spielfeldes und Simulieren des jeweiligen Zuges als nächsten Zug (für alle vier)
2. Zufällig generierte Züge spielen bis "Game Over" erreicht ist
3. Den bei der Simulation erreichten Score zurückgeben und diesen Wert speichern<br>
--> Schritt 1-3 erneut durchlaufen (z.B. 500 mal) und die Scores summieren<br>
--> Nach den Durchläufen wird der entsprechende Zug mit dem höchsten Score ausgeführt und der Algorithmus wird auf dem neuen Spielfeld erneut aufgerufen

Beim von uns implementierten Algorithmus werden folgende Werte erreicht (10 Versuche je Reihe, gerundet):

| Wiederholungen  | Max Tile | AvG Tile | Max Score | AvG Score | AvG Time | Gewonnen |
| ----------------| --------- | ------- | --------- | --------- | -------- | -------- |
|         10      | 2048      | 1029    | 27336     | 13058     | 83s      | 30%      |
|        100      | 4096      | 2663    | 60680     | 39572     | 259s     | 90%      |
|        500      |           |         |           |           |          | 100%     |

Die Testergebnisse sind von Feldgröße 4x4 und Spielmodus "Random". Aufgrund der Rechenzeit wird diese Konfiguration empfohlen.

Da bei 500 bereits 100% der zehn Versuche gewonnen wurden, werden keine weiteren Daten erfasst. Theoretisch kann jedoch auch mit 1500 Wiederholungen gespielt werden. Ab dem Bereich von ca. 1000 Wiederholungen merkt man jedoch eine klare Verzögerung durch die Rechenzeit. 

# Umsetzung
Die Intialisierung erfolgt durch den Konstruktor. Durch diesen wird ein "GameOptions"-Objekt übergeben, in welchem zum Beispiel die Anzahl der Wiederholungen der Simulation pro Zug oder der Modus gespeichert ist. 


Die Methode ```public Directions calculateNextDirection(Tile[][] pField)``` wird extern für jeden Zug aufgerufen. 
In ihr folgt die Zuordnung der Scores zu den Zügen durch eine HashMap. Folgend wird die for-schleife so oft durchlaufen, wie der Nutzer die Zahl der Wiederholungen pro Zug angegeben hat. Standardmäßig sind 250 eingestellt. 

```java
Map<Directions,Integer> appearances = new HashMap<>();
appearances.put(Directions.UP,0);
appearances.put(Directions.DOWN,0);
appearances.put(Directions.LEFT,0);
appearances.put(Directions.RIGHT,0);
int up, down, left, right;

for(int i = 0; i < aRounds; i++)
{
      up = getScore(pField, Directions.UP);
      down = getScore(pField, Directions.DOWN);
      left = getScore(pField, Directions.LEFT);
      right = getScore(pField, Directions.RIGHT);

      appearances.put(Directions.UP, appearances.get(Directions.UP)+up);
      appearances.put(Directions.DOWN, appearances.get(Directions.DOWN)+down);
      appearances.put(Directions.LEFT, appearances.get(Directions.LEFT)+left);
      appearances.put(Directions.RIGHT, appearances.get(Directions.RIGHT)+right);
}
var direction =  Collections.max(appearances.entrySet(), Map.Entry.comparingByValue()).getKey();
return direction;
```

Zum Schluss wird die Direction mit dem höchsten Score zurückgegeben und der Zug ausgeführt. 
Unten sieht man die immer aufgerufene Methode ```public int getScore(Tile[][] pField, Directions pDirection)```. 

```java
Tile[][] newField;
aTileCreator.generateField(pField.length);
newField = aGameController.calculateNewField(pDirection, Utilities.copyField(pField));
newField = aTileCreator.generateNewNumber(newField, 2, 4);
while(!aGameController.isGameOver(newField))
{
      newField = aGameController.calculateNewField(makeRandomMove(), newField);
      newField = aTileCreator.generateNewNumber(newField, 2, 4);
}
return aGameController.getScore();
```

Für jede Simulation muss das Feld erst kopiert werden, dann wird die Methode ```calculateNewField(Direction direction, Tile[][] virtualField)``` aus dem Game-Controller aufgerufen und der Move gespielt. Danach werden randomisiert die Züge gemacht, bis zum Game Over. Dies wird durch die eigens implementierte Methoden ```isGameOver(Tile[][] virtualField)``` ```Directions makeRandomMove()```und überprüft. In letzterem wird einfach eine zufällige Direction ausgewählt.
```java
Directions direction;
int randomNum = ThreadLocalRandom.current().nextInt(1, 4 + 1);
switch (randomNum)
{
     case 1: direction = Directions.UP; break;
     case 2: direction = Directions.DOWN; break;
     case 3: direction = Directions.LEFT; break;
     case 4: direction = Directions.RIGHT; break;
     default: direction = Directions.UP; break;
}
return direction;
```

Erstere (```isGameOver(Tile[][] virtualField)```) sieht folgendermaßen aus:
```java
for(int i = 0; i < virtualField[0].length; i++)
{
     for(int j = 0; j < virtualField[0].length; j++)
{
     if(virtualField[i][j] == null) return false;
}
}
if(checkForNeighbours(virtualField)) return false;
return true;
```

Damit sollten die relevantesten Sachen abgehandelt sein.