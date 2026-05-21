# Notulen - Buggler
> Notules zijn in het Nederlands geschreven, omdat we alle meetings etc. in het Nederlands uitvoeren. Ze bevatten verslagen van meetings, sprint reviews, en retrospectives.

---

## Sprint 1 - 18 maart t/m 10 april

---

### Meeting: First level concept

**Doel:** Elk teamlid presenteert een game-idee; samen kiezen we het beste concept.

#### Ronde 1 - ingediende ideeën

- Split Wheel
- Did Netflix Do
- Florist Simulator
- TSA Simulator
- Hot Apple Pie
- Pit Stop Simulator
- Moving Out

#### Ronde 2 - shortlist

- Moving Out *(later hernoemd naar Buggler)*
- Florist Simulator
- Potion Game

#### Uitkomst

De shortlist is gepitcht aan de opdrachtgever. Het gekozen concept is **Buggler** (gebaseerd op Moving Out).

---

### Meeting: Level design

#### Core loop

De speler gooit items uit het raam. Een vogel vangt ze op en brengt waardevolle items naar zijn nest. Zodra het level leeg is, springen de insect-spelers uit het raam.

#### Hoe weet de speler wat hij moet doen?

- Tutorial
- Cutscène waarin de insecten uit het raam springen

#### Itemschade

Items kunnen beschadigd raken. Bij schade geldt:

- De waarde van het item in je hand daalt
- Het item breekt sneller

De exacte waarde is niet zichtbaar. Items hebben een glanzend effect dat zwakker wordt elke keer dat het item valt.

#### Speelbare lobby

De speler start in een vogelnest. Om het spel te beginnen vallen de insect-spelers vanuit het nest het level in.

---

### Sprint Review 1

**Periode:** 18 maart t/m 10 april

#### Feedback van opdrachtgever

- Begin de presentatie met het uitleggen van het volledige concept.
- De bediening met de controller moet vloeiend aanvoelen - geen lag, geen schokkerige beweging.
- Maak duidelijk: wat doe je, wat is er leuk aan, en hoe werk je samen?
- Denk goed na over de samenwerking en hoe lang het duurt om het level te voltooien. Houd het niet te ingewikkeld.
- Direct control = geen lag. Gebruik een USB-dock indien nodig. Speel lokaal via kabel als dat vloeiender is.
- Nodig de opdrachtgever na de presentatie uit in een ruimte met sterk wifi als de wifi tijdens de presentatie slecht is.
- Er zijn nog geen werkende multiplayer-mechanics in het spel.
- Test de camerahoeken in het level. Zijn de muren te hoog, maak ze dan kleiner of transparant.
- Toon toekomstige voortgang en plannen.

#### Multiplayer mechanic-ideeën

| Idee | Omschrijving | Kanttekening |
|---|---|---|
| **Mouse trap** | Speler 1 zit vast in een muizenval; Speler 2 bevrijdt hem. | Mogelijk te complex; weinig tijd voor animaties. |
| **Timer** | 5 minuten om het level leeg te stelen. | Dwingt tot samenwerking door tijdsdruk. |
| **Maskers & schilderijen** | Interactie met kunst trekt bewakers af. | Simpele distraction-mechanic. |
| **Hatch** | Speler 1 opent luik, Speler 2 kruipt erdoor en vice versa. | Vereist minimaal 2 spelers. |
| **Camera's** | Knop drukt camera tijdelijk uit; camera heeft een field of view. | Camera draait van links naar rechts; blijf buiten het zichtsveld. |

#### Level layout - actiepunten

- [ ] Muren lager en smaller maken zodat ze minder dominant zijn.
- [ ] Verschillende layouts uitproberen.
- [ ] Boomstam naar beneden verlengen zodat het level niet zweeft.

---

### Retrospective Sprint 1

#### Positief

- Concept-ideeën
- Leuke gameplay
- GitHub co-op
- Concept, art en referentieborden

#### Verbeterpunten

- Meer game-concepten nodig
- Te veel artwork, te weinig dev-werk te laten zien
- Te laat komen

#### Start met doen

- Planning en communicatie
- Multiplayer-mechanics & gameplay verder uitwerken
- Documentatie bijhouden
- Teambuilding
- Minder rondlummelen

#### Stop met doen

- Steeds nieuwe concepten bedenken
- Te veel niet-schoolgerelateerde dingen doen tijdens schooluren

---

## Sprint 2 - 12 april t/m 24 april

---

### Sprint Review 2

**Periode:** 12 april t/m 24 april

#### Feedback van opdrachtgever

- Gebruik het feit dat developers er niet zijn niet als excuus - blijf doorwerken bij obstakels.
- Zonder speelbare build is feedback geven niet mogelijk.
- Hoe dicht kunnen we komen bij een game die door twee spelers gespeeld kan worden?
- De art ziet er mooi uit; bewakers zijn leuk, maar de witte bloemen als achtergrond zijn afleidend.
- De game oogt erg flat. Voeg meer chrome toe. Geef de flat style een meer 3D-effect.
- Kwaliteit verbetert - zorg dat je de trend bijhoudt.

#### Uitdagingen

- Wanneer bugs verschijnen is er een cooldown, waardoor je minder items kunt oppakken.
- Er is een vijand, wat druk creëert.

#### Actiepunten

- [ ] Zo snel mogelijk een playtest doen met mensen die de gameloop niet kennen.
- [ ] Letten op wat moeilijk en makkelijk is voor testspelers.
- [ ] Vragen stellen: wat is het beste en slechtste onderdeel van de game?
- [ ] Zo snel mogelijk samenkomen en de top 3 van wins en frustraties bespreken.
- [ ] Alternatief voor de vijand-mechanic onderzoeken.
- [ ] Higher stakes toevoegen (afhankelijk van school).
- [ ] Fake gameplay: split-screen bovenin met controllers die bediend worden via joysticks.
- [ ] Joystick centreren op de controller.

#### Bekende problemen

- Camera voelt niet goed aan.
- Er is geen duidelijk doel.
- Interactie is niet optimaal.
- Er zijn geen bedreigingen.
- Controls zijn te traag.
- Er gebeurt niets nadat je alles gestolen hebt.
- Meer breadcrumbs nodig (begeleiding voor de speler).

#### Wat werkt al wel

- Rondlopen en items oppakken voelt leuk aan.

#### Kernprincipe voor komende sprint

> Data is king. Maak de game eerst leuk, dan pas mooi.
