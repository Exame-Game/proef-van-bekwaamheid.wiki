# Node Graph

**Scripts:** `Node.cs`, `NodeGraphBuilder.cs`, `NodeButton.cs`, `NodeButtonManager.cs`

De wereld is opgebouwd als een graaf van `Node`-objecten. `NodeGraphBuilder` draait bij het opstarten en verbindt automatisch nodes die dicht bij elkaar liggen op hetzelfde oppervlaktevlak.

---

| Ontwerpkeuze: automatische verbindingen |
| --- |
Nodes worden automatisch verbonden bij runtime in plaats van handmatig in de editor. Dit heeft twee voordelen. Ten eerste verandert de geometrie van levels tijdens het spelen — wanneer de wereld verschuift moeten de nodeverbindingen opnieuw worden opgebouwd, wat met `RebuildGraph()` in één aanroep gebeurt. Ten tweede maakt het het bouwen van levels veel eenvoudiger: een designer plaatst alleen nodes zonder elk paar handmatig te koppelen.

---

| Ontwerpkeuze: camera-geprojecteerde afstand (`Flatten()`) |
| --- |
In plaats van gewone 3D-afstand gebruikt de `NodeGraphBuilder` een camera-geprojecteerde afstand om te bepalen of twee nodes verbonden zijn. Dit is een directe keuze die voortkomt uit het kernmechanisme van het spel: optische illusies, vergelijkbaar met Monument Valley. Twee nodes die in de echte 3D-wereld ver uit elkaar liggen kunnen vanuit het camerastandpunt op elkaar lijken te liggen. Door afstand te meten op het cameravlak in plaats van in de 3D-ruimte, verbindt het systeem nodes die er voor de speler verbonden *uitzien* — ook al zijn ze dat geometrisch niet.

---

| Verbindingsregels |
| --- |
* Twee nodes verbinden als hun camera-geprojecteerde afstand binnen `_overlapTolerance` valt.
* Nodes op verschillende oppervlaktenormalen (`transform.up`) verbinden niet, omdat een speler niet van het ene oppervlak naar het andere kan stappen.
* Nodes kunnen handmatig worden uitgesloten via `ConectionBlackList`, voor gevallen waar twee nodes wel op elkaar lijken te liggen maar bewust niet verbonden mogen zijn.

---

| NodeButton |
| --- |
**NodeButton** breidt `Node` uit en vuurt `OnPressed` / `OnReleased` events af wanneer een speler erop stapt of ervan afstapt. `NodeButtonManager` beheert alle knoppen in een scène, spawnt visuele knopobjecten erboven en animeert ze via DOTween bij indrukken en loslaten.

---

