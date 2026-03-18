# Interactable Systeem

**Scripts:** `Interactable.cs`, `InteractableSystem.cs`, `InteractableStates.cs`, `SlideInteractable.cs`, `HandleInteractable.cs`

Een state-machine-gebaseerd systeem voor sleepbare en roteerbare puzzelobjecten.

| Ontwerpkeuze |
| --- |
Er is gekozen voor een state machine omdat dit het implementatieproces van nieuwe interactable types soepeler maakt. Door gedrag per state te scheiden (`OnEnterState`, `OnUpdateState`, `OnExitState`) is het duidelijk waar logica thuishoort en hoeft er bij het toevoegen van een nieuwe state geen bestaande code aangepast te worden.

---

| States |
| --- |
| `Idle` | Het object wordt niet gebruikt |
| `Selected` | Het object is aangeklikt maar beweegt nog niet |
| `Moving` | Het object wordt actief gesleept of gedraaid |

---

| InteractableSystem |
| --- |
`InteractableSystem` verwerkt input (muis/pointer) en beheert welk `Interactable`-object momenteel geselecteerd is. Het delegeert pointer-events naar het geselecteerde object:
* `OnPointerDown` – aangeklikt
* `OnPointerDrag` – ingehouden en gesleept
* `OnPointerReleased` – losgelaten

---

| SlideInteractable |
| --- |
Schuift een object langs een gedefinieerde as, begrensd tussen twee constraintpunten. Snaps naar gehele eenheden bij loslaten. Ondersteunt optionele materiaalwissel en DOTween-animatie tijdens het slepen.

---

| HandleInteractable |
| --- |
Roteert een object rond een ankerpunt op een gedefinieerde as. Ondersteunt snapping naar hoekstappen (bijv. elke 90°) en een optionele vergrendelingstoestand. Bevat editor-gizmos om het rotatievlak te visualiseren.

---