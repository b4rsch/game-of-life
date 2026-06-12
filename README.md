# Coding Challenge: Silent Pairing – Conway's Game of Life

Willkommen zu dieser Coding Challenge! Dies ist eine Übung in **Silent Pairing** und agilem Refactoring unter Zeitdruck.

## 📋 Die Regeln
1. **Keine Absprache:** Während der gesamten Challenge dürft ihr euch nicht über den Code, die Architektur oder die Strategie unterhalten.
2. **Der 5-Minuten-Wechsel:** Alle 5 Minuten wechselt die Person an der Tastatur. Wenn der Timer klingelt, werden die Hände **sofort** von der Tastatur genommen (auch wenn der Code mitten in einer Zeile steht oder nicht kompiliert!).
3. **Kein Löschen:** Es darf kein bereits geschriebener Code gelöscht werden. Ihr müsst mit dem arbeiten, was eure Vorgänger hinterlassen haben. Anpassungen und Erweiterungen sind erlaubt, radikale "Resets" nicht.
4. **Kommentare:** Code-Kommentare sind erlaubt, um zu dokumentieren, was der Code *tut*. Es ist strengstens verboten, Kommentare als Arbeitsanweisungen oder Nachrichten an den Partner zu nutzen (z.B. `// TODO: Mach hier die Schleife weiter`).

---

## 🎯 Die Aufgabe
Programmiert eine vereinfachte Version von **Conways Spiel des Lebens (Game of Life)** als Konsolenanwendung.

### Die Spielregeln des Game of Life:
Das Spielfeld besteht aus einem zweidimensionalen Raster (z.B. 10x10) aus Zellen. Jede Zelle ist entweder **lebendig** oder **tot**. In jeder Runde (Tick) aktualisiert sich das Spielfeld nach folgenden Regeln:
1. **Einsamkeit:** Eine lebendige Zelle mit weniger als zwei lebendigen Nachbarn stirbt.
2. **Überbevölkerung:** Eine lebendige Zelle mit mehr als drei lebendigen Nachbarn stirbt.
3. **Überleben:** Eine lebendige Zelle mit zwei oder drei lebendigen Nachbarn lebt weiter.
4. **Geburt:** Eine tote Zelle mit genau drei lebendigen Nachbarn wird neugeboren.

### Euer Ziel nach 60 Minuten:
* Das Spiel lässt sich starten und initialisiert ein Startmuster (z.B. zufällig oder fest definiert).
* Das Spiel läuft für mindestens 5 Generationen automatisch oder per Tastendruck durch.
* Das Spielfeld wird in jeder Generation sauber in der Konsole ausgegeben.

Viel Erfolg! Die Zeit läuft... ⏱️
