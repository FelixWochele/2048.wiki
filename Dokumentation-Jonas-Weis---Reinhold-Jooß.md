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
--> Schritt 1-3 erneut durchlaufen (z.B. 500 mal) und die Scores summieren (im Fall von 500 Wiederholungen also pro Zug 2000 Simulationen)<br>
--> Nach den Durchläufen wird der entsprechende Zug mit dem höchsten Score ausgeführt und der Algorithmus wird auf dem neuen Spielfeld erneut aufgerufen

Beim von uns implementierten Algorithmus werden folgende Werte erreicht (10 Versuche je Reihe, gerundet):

| Wiederholungen  | max Tile | avg Tile | max Score | avg Score | avg Time | Gewonnen | Score/Sek |
| ----------------| --------- | ------- | --------- | --------- | -------- | -------- | --------- |
|         10      | 2048      | 1029    | 27336     | 13058     | **83s**  | 30%      | 134       |
|        100      | **4096**  | 2764    | 60680     | 41175     | 270s     | 90%      | **148**   |
|        250      | **4096**  | 2901    | 78800     | 50208     | 439s     | 90%      | 109       |
|        500      | **4096**  | 3481    | **79904** | 57502     | 704s     | **100%** | 80        |
|       1000      | **4096**  | **3686**| 79104     | **62804** | 1501s    | **100%** | 41        |
|       1500      | **4096**  | 2867    | 79828     | 51398     | 1491s    | **100%** | 33        |

Die Tests wurden bei einer Feldgröße von 4x4 und im Spielmodus "Random" durchgeführt (Achtung: Aufgrund der Rechenzeit von MinMax wird diese Konfiguration empfohlen). 
Pro Versuchsreihe werden 10 Spiele gespielt. Es ist zu erkennen, dass 100 und 250 Wiederholungen schon sehr gute Scores erreichen, jedoch ein von zehn mal vor der 2048 scheiterten. Bei 500 Wiederholungen wurde die 2048 jedes mal erreicht. Standardmäßig sind 250 Wiederholungen eingestellt. 
Die Versuchsreihe für 1500 Wiederholungen überrascht mit einer schlechteren Performance als die mit 500 Wiederholungen. Aufgrund der Ausführungsdauer wird jedoch generell ein Maximum von 500-1000 Wiederholungen empfohlen, besonders schnell sind 100 - 250 Wiederholungen. 

# Umsetzung
Bei der Initialisierung wird ein "GameOptions"-Objekt an den Konstruktor übergeben, in welchem zum Beispiel die Anzahl der Wiederholungen der Simulation pro Zug oder der Modus gespeichert ist. 


Die Methode ```Directions calculateNextDirection(Tile[][] pField)``` wird extern für jeden Zug aufgerufen. 
In ihr folgt die Zuordnung der Scores zu den Zügen durch eine HashMap. Folgend wird die For-Schleife so oft durchlaufen, wie es vom Nutzer im Menü durch einen Slider eingestellt wurde.

```java
Map<Directions,Long> appearances = new HashMap<>();
appearances.put(Directions.UP,0L);
appearances.put(Directions.DOWN,0L);
appearances.put(Directions.LEFT,0L);
appearances.put(Directions.RIGHT,0L);
int up, down, left, right;

for(int i = 0; i < aRounds; i++)
{
      up = getScore(pField, Directions.UP);
      down = getScore(pField, Directions.DOWN);
      left = getScore(pField, Directions.LEFT);
      right = getScore(pField, Directions.RIGHT);

      appearances.put(Directions.UP, appearances.get(Directions.UP)+Long.valueOf(up));
      appearances.put(Directions.DOWN, appearances.get(Directions.DOWN)+Long.valueOf(down));
      appearances.put(Directions.LEFT, appearances.get(Directions.LEFT)+Long.valueOf(left));
      appearances.put(Directions.RIGHT, appearances.get(Directions.RIGHT)+Long.valueOf(right));
}
var direction =  Collections.max(appearances.entrySet(), Map.Entry.comparingByValue()).getKey();
return direction;
```

Zum Schluss wird die Direction mit dem höchsten Score zurückgegeben und der Zug ausgeführt. 
Hierunter findet man die iterativ aufgerufene Methode ```int getScore(Tile[][] pField, Directions pDirection)```:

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

Für jede Simulation muss das Feld erst kopiert werden, dann wird die Methode ```Tile[][] calculateNewField(Direction direction, Tile[][] virtualField)``` aus dem GameController aufgerufen und der Move ausgeführt. Danach werden zufällig generierte Züge gemacht, bis das Game Over erreicht ist. Die Züge werden mit der Methode ```Directions makeRandomMove()``` generiert und anschließend das Game Over mit ```boolean isGameOver(Tile[][] virtualField)``` vom GameController überprüft.

```Directions makeRandomMove()```:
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

```boolean isGameOver(Tile[][] virtualField)```:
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