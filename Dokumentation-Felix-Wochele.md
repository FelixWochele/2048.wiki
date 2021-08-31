## Zuständigkeit

+ Github Repository
+ Gesamte GUI 
+ GameController (Logische Ausführung der Züge)
+ RandomTileCreator (Spielmodus Random)

Diese Bereiche beinhalten folgende Dateien: 

+ [2048\UI\src\View\\.](https://github.com/FelixWochele/2048/tree/master/UI/src/View)
+ [2048\UI\src\Styles\\.](https://github.com/FelixWochele/2048/tree/master/UI/src/Styles)
+ [2048\Controller\src\Game\GameController.java](https://github.com/FelixWochele/2048/blob/master/Controller/src/Game/GameController.java)
+ [2048\Controller\src\Game\TileCreator\RandomTileCreator.java](https://github.com/FelixWochele/2048/blob/master/Controller/src/Game/TileCreator/RandomTileCreator.java)

## Architektur 

### GUI

Die GUI Dateien sind unterteilt in

+ [...]View.java 
+ [...]View.fxml
+ I[...]View.fxml (Interface)

so besteht eine Logik nahe dem GUI, die aber nur die Ausgabe des Controllers verarbeitet und für das korrekte Anzeigen sorgt. So ist eine klare Abtrennung zwischen tatsächlicher Logik und GUI gegeben. 
Die Navigation in den Menüs ist ausschließlich in dem GUI Projekt und den einzelnen Unterordnern realisiert und der Controller so nur für die reine Spiellogik zuständig. Jeder Unterordner im Projekt GUI bildet eine Ebene des Menüs ab. Zum Beispiel ist in [2048/UI/src/View/Game/GameView.java](https://github.com/FelixWochele/2048/blob/master/UI/src/View/Game/GameView.java) die Spielfeldoberfläche und in [2048/UI/src/View/Highscore/HighscoreView.java](https://github.com/FelixWochele/2048/blob/master/UI/src/View/Highscore/HighscoreView.java) ist die Oberfläche zum Abrufen der Highscores definiert. 

### Random Spielmodus

In diesem Spielmodus werden zu Beginn zwei Kacheln erzeugt und nach jedem darauffolgenden Zug eine weitere. Es besteht die möglichkeit einer Kachel mit dem Wert 2 oder 4, mit der jeweiligen Chance von 90% und 10%. Die Kacheln werden nur auf freien Feldern platziert. 

### GameControler 

Der Game Controller wird von dem GUI nach einem entsprechenden Tastendruck aufgerufen. Dieser führt den Zug Logisch aus und ruft die Funktion (je nach Spielmodus) auf, welche eine neue Kachel erzeugt. Nach dem logische Ausführen des Zuges brechnet die GUI mit Hilfe des aktuellen Feldes die auszuführenden Animationen und führt diese aus. Durch das vorherige und aktuelle Spielfeld können alle Animationen berechnett werden ([GameView.java](https://github.com/FelixWochele/2048/blob/master/UI/src/View/Game/GameView.java))

### GUI <-> GameController

Das GUI und die Spiellogik sind in zwei unterschiedliche Projekte unterteilt, sodass eine klare Abgrenzung vorhanden ist. Das GUI kann so nur auf den Controller zugreifen und gibt Daten über eine Interface Schnittstelle weiter. 