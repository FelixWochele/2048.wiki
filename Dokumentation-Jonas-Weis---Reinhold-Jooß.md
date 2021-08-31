# Zuständigkeit
* AI-Player
... und alle nötigen Anpassungen, z.B. im Game-Controller. 

# Theorie
Zur Lösung soll ein Monte-Carlo-Algorithmus verwendet werden. 
Es handelt sich um einen nicht-deterministischen Algorithmus, für den vor allem das "Gesetz der großen Zahlen" eine Grundlage bildet. 
Konkret wird bei jedem Zug unterschieden zwischen vier möglichen Richtungen: "UP", "DOWN", "LEFT", "RIGHT". 
Der Algorithmus geht folgendermaßen vor:
1. Kopieren des Spielfeldes und simulieren des jeweiligen der vier Züge als nächsten Zug (für alle vier)
2. Randomisiert Züge spielen bis zum Game Over
3. Score beim Game Over zurück geben und diesen Wert speichern
--> All dies erneut durchlaufen (z.B. 500 mal) und die Scores summieren
--> Nach den Durchläufen jenen Zug nehmen, welcher den höchsten Score hat

Beim von uns implementierten Algorithmus werden folgende Werte erreicht (10 Durchgänge):
...

# Umsetzung

Die Methode ```public Directions calculateNextDirection(Tile[][] pField)``` wird von extern für jeden Zug aufgerufen. 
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

Zum Schluss wird die größte Direction zurückgegeben und der Zug ausgeführt. 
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