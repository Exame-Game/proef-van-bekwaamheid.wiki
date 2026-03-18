# UI & Menu's

**Scripts:** `MainMenu.cs`, `OverlayMenu.cs`, `SceneSwitchManager.cs`

| Ontwerpkeuze |
| --- |
`SceneSwitchManager` is opgezet als een persistente singleton zodat hij vanuit elke scène en elk script aangeroepen kan worden zonder een directe referentie nodig te hebben. In de uiteindelijke implementatie wordt hij voornamelijk vanuit UnityEvents gebruikt, maar de singleton opzet hield de optie open om hem ook vanuit code aan te roepen.

---

| MainMenu |
| --- |
Beheert het titelscherm:
* Starten van het spel
* Openen van instellingen
* Opslaan van audiovoorkeuren
* Start de hoofdmenumuziek bij het laden van de scène

---

| OverlayMenu |
| --- |
In-game pauze/instellingen-overlay:
* Openen en sluiten van het menupaneel
* Terugkeren naar het hoofdmenu
* Opslaan van audiovoorkeuren bij sluiten

---

| SceneSwitchManager |
| --- |
Persistente singleton die `SceneManager.LoadScene` omhult voor gebruik vanuit UnityEvents. Blijft bestaan tussen scènewisselingen.

---
