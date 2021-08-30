 Adrian Liehner:
# Zuständig für Geschäftslogik: MinMax-Algorithmus

Dateien: 
	- MinMaxTileCreator.java
	- MinMaxTileCreatorCooperative.java
	- MinMaxTileCreatorTest.java
	- MinMaxTileCreatorCooperativeTest.java

## Beschreibung der Dateien

### MinMaxTileCreator.java
Zuständig für das Platzieren von neuen Tiles nach dem MinMax-Algorithmus. Dabei sollen die Tiles immer so Platziert werden, das es möglichst schwer für den Spieler ist, einen hohen score zu erreichen. 

### MinMaxTileCreatorCooperative.java
Zuständig für das Platzieren von neuen Tiles nach dem MinMax-Algorithmus. Dabei sollen die Tiles immer so Platziert werden, das es möglichst einfach für den Spieler ist, einen hohen score zu erreichen. 

### MinMaxTileCreatorTest.java
Testet MinMaxTileCreator.java auf Funktionsfähigkeit.

### MinMaxTileCreatorTestCooperative.java
Testet MinMaxTileCreatorCooperative.java auf Funktionsfähigkeit.

## Kurze Beschreibung der Funktionsweise des MinMax-Algorithmus

Der MinMax-Algorithmus wird verwendet, um den Optimalen Spielzug (platzieren von neuen Karten/Tiles) zu ermitteln. Dabei gibt es eine Methode "max", welche den optimalen Spielzug für das Platzieren neuer Karten ermittelt, und eine Methode "min", welche den optimalen Spielzug für den Spieler zu einem gegebenen Spielfeld ermittelt. 
Die Methoden "min" und "max" rufen sich abwechselnd gegenseitig rekursiv auf, bis zu einer angegebenen Suchtiefe. So kann der Algorithmus den insgesamt besten Spielzug finden. 

Der Algorithmus kann sowohl auf einen hohen Score als auch auf einen niedrigen score angesetzt werden, sodass er sowohl als Kooperativer wie auch als Gegenspieler fungieren kann. 



