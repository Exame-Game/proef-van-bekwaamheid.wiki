# Beweging & Pathfinding

**Scripts:** `Movement.cs`, `Node.cs`, `NodeGraphBuilder.cs`

Spelers bewegen door op een node in de wereld te klikken of te tikken. Het systeem schiet een raycast vanuit de camera naar het aangeklikte punt, bepaalt de doelnode en voert een BFS (breadth-first search) uit om het kortste pad te vinden. De speler beweegt vervolgens via een coroutine stap voor stap langs dat pad.

| Ontwerpkeuze |
| --- |
Er is gekozen voor BFS in plaats van A* omdat de node graphs in dit spel klein zijn (maximaal ~50 nodes). A* biedt betere performantie op grote graphs door het gebruik van een heuristiek, maar dat voordeel is op deze schaal niet merkbaar. BFS is eenvoudiger te implementeren en te onderhouden, zonder in te leveren op functionaliteit.

---

| Belangrijke gedragingen |
| --- |
* Beweging werkt via point-and-click op zowel desktop (muis) als mobiel (touch).
* Elke node kan als `Occupied` worden gemarkeerd, zodat andere spelers er niet in kunnen bewegen.
* Bij nodes die op verschillende dieptes ten opzichte van de camera liggen, wordt een positieverschuiving toegepast zodat de speler langs het platte schermvlak beweegt. Dit wordt afgehandeld door de `Flatten()` helper, die wereldposities projecteert op het cameravlak.
* De speler draait voor elke stap richting de bewegingsrichting op de Y-as.
* Animator triggers (`walk` / `idle`) worden afgevuurd bij het begin en einde van de beweging.

---

| Splitsen & Samenvoegen |
| --- |
* Speler 0 kan `Split()` aanroepen, waardoor een tweede speler (Speler 1) op een aangrenzende node wordt geactiveerd.
* Terwijl gesplitst reageert alleen de speler met `_inControl` op input. `SwitchInControl()` wisselt de controle tussen hen.
* `Merge()` deactiveert Speler 1 en geeft volledige controle terug aan Speler 0, mits Speler 1 op een aangrenzende node staat.

---