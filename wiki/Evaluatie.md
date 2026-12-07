# Evaluatie

[← Wiki-startpagina](README.md) · [GenAI-gebruik →](GenAI-gebruik.md)

## Gebruikerstest van iteratie 4

Iteratie 4 is getest met vier Business Analysts uit de doelgroep. De deelnemers kregen geen stapsgewijze uitleg, maar werden gevraagd het dashboard zelfstandig te gebruiken en de mogelijkheden te ontdekken. Tijdens het gebruik is geobserveerd waar zij op klikten, welke functies zij vonden en welke onderdelen onopgemerkt bleven. Daarnaast is gevraagd welke informatie zij nodig hebben om te bepalen of een AI-gegenereerde samenvatting bruikbaar is voor verdere besluitvorming.

De test was exploratief en is uitgevoerd met een kleine groep. De uitkomsten geven richting aan het volgende ontwerp, maar kunnen niet zonder aanvullend onderzoek worden gegeneraliseerd naar alle Business Analysts.

### Observaties

- Drie van de vier deelnemers ontdekten dat zij op een gearceerde zin konden klikken om een mogelijke bronpassage te openen.
- Twee van de vier deelnemers ontdekten de aanpasbare splitscreenbreedte. Zij vonden deze functie bruikbaar.
- Bij het informatievenster klikten meerdere deelnemers naast de pop-up om deze te sluiten. Deze interactie werd in iteratie 4 nog niet ondersteund.
- Het was niet voor iedere deelnemer duidelijk dat de tekst in de samenvatting aanklikbaar was.
- Deelnemers zochten vooral naar claims die mogelijk onjuist of onvoldoende onderbouwd waren. De algemene percentages boden hiervoor onvoldoende handelingsperspectief.
- Deelnemers wilden eerst de belangrijkste aandachtspunten zien, in plaats van alle claims zelf te moeten doorlopen.

### Punten die worden meegenomen naar het ontwerp van iteratie 5

| Gebruikersfeedback op iteratie 4 | Mee te nemen naar het ontwerp van iteratie 5 |
|---|---|
| De klikbare gearceerde tekst werd niet door iedereen ontdekt. | De aanklikbaarheid van claims moet duidelijker worden gemaakt met een zichtbare instructie, legenda en herkenbare markering. |
| De splitscreenaanpassing werd slechts door twee deelnemers gevonden, maar wel als bruikbaar ervaren. | De handgreep tussen de panelen moet beter zichtbaar en herkenbaar worden gemaakt. |
| Gebruikers klikten buiten het informatievenster om het te sluiten. | Een pop-up moet kunnen worden gesloten met de sluitknop, de Escape-toets en door buiten het venster te klikken. |
| De tekst onder de broncontrole werd als overbodig ervaren. | Alleen de noodzakelijke uitleg en beperkingen worden getoond. Herhalende tekst wordt verwijderd. |
| Gebruikers wilden vooral gewaarschuwd worden wanneer een claim controle nodig heeft. | Het dashboard moet aandachtspunten actief tonen, zodat de analist niet eerst iedere claim afzonderlijk hoeft te openen. |
| Claims zonder gevonden bron moeten direct zichtbaar zijn. | Claims zonder bronvoorstel krijgen een herkenbare waarschuwing of markering. Daarbij moet duidelijk blijven dat een ontbrekend bronvoorstel niet automatisch betekent dat de claim onjuist is. |
| Laag scorende of onvoldoende onderbouwde claims moeten als eerste worden gecontroleerd. | Aandachtspunten worden geprioriteerd, zodat de analist begint met de claims waarvoor de meeste controle nodig is. |
| De beoordeling van de volledige samenvatting was te algemeen. | Resultaten worden waar mogelijk per afzonderlijke claim en per relevant onderdeel weergegeven. |
| Sommige deelnemers wilden minder nadruk op percentages, terwijl anderen de scores wel wilden blijven zien. | Er wordt een gelaagde weergave onderzocht: waarschuwingen en vervolgacties staan voorop, terwijl scores beschikbaar blijven als aanvullende onderbouwing. |
| Gebruikers wilden begrijpelijkere benamingen en uitleg over waarom iets mogelijk goed of slecht is. | Technische termen worden vertaald naar taakgerichte taal en iedere melding krijgt een korte uitleg en een mogelijke vervolgactie. |
| Business Analysts willen bevindingen later kunnen vastleggen. | Er wordt onderzocht hoe analisten per claim een notitie of beoordeling kunnen toevoegen. |
| Bij creditrapporten blijft menselijke controle noodzakelijk. | Het ontwerp moet duidelijk maken dat positieve automatische resultaten geen vervanging zijn voor menselijke controle bij beslissingsrelevante claims. |
| Voor technische onderbouwing zijn correctheid, brongebondenheid en volledigheid belangrijk. | Voor een latere technische uitwerking worden correctness, groundedness en completeness afzonderlijk onderzocht en gevalideerd met betrouwbare gelabelde data. |
| Documenttitels en hoofdstukkoppen zijn geen inhoudelijke claims. | Titels en hoofdstukkoppen worden uitgesloten van claimcontrole, bronmatching en metriekberekeningen. |

Deze punten vormen input voor een latere iteratie 5. In dit stadium is nog niet vastgesteld dat de voorgestelde aanpassingen de gevonden problemen daadwerkelijk oplossen; daarvoor is na het nieuwe ontwerp opnieuw een gebruikerstest met de doelgroep nodig.

---
[Naar onderzoek](Onderzoek.md) · [Naar ontwikkeling](Ontwikkeling.md) · [Naar besluiten](Besluiten-en-wijzigingen.md)
