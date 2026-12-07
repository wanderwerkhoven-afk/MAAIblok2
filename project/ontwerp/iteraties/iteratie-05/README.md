# Ontwerpiteratie 05 — taakgerichte claimcontrole

**Status:** prototype op basis van een exploratieve gebruikerstest met vier Business Analysts. Validatie van iteratie 5 moet nog worden uitgevoerd.

## Aanleiding en testopzet

Vier Business Analysts kregen iteratie 4 van SummaryCheck te zien. Zij kregen geen stapsgewijze uitleg, maar werden gevraagd de toepassing zelfstandig te verkennen. Tijdens de sessies is geobserveerd waar zij op klikten, welke functies zij ontdekten en welke functies onopgemerkt bleven. Daarnaast is inhoudelijke feedback verzameld over de informatie en vervolghandelingen die zij nodig hebben om een samenvatting te beoordelen.

Dit was een kwalitatieve, exploratieve test met een kleine steekproef. De aantallen hieronder beschrijven uitsluitend deze vier deelnemers en zijn niet generaliseerbaar naar alle Business Analysts.

## Belangrijkste observaties

| Observatie | Resultaat | Interpretatie |
|---|---:|---|
| Klikken op gemarkeerde tekst om een bronpassage te openen | 3 van 4 deelnemers ontdekten dit | De interactie is bruikbaar, maar niet voor iedereen voldoende zichtbaar |
| Split-screenbreedte aanpassen | 2 van 4 deelnemers ontdekten dit | De functie werd bruikbaar gevonden, maar de affordance is onvoldoende opvallend |
| Informatievenster sluiten | Meerdere deelnemers klikten buiten het venster | Sluiten via de achtergrond is een verwachte interactie en ontbrak |
| Betekenis van klikbare samenvatting | Niet voor iedereen duidelijk | Alleen hovermarkering en begeleidende tekst zijn onvoldoende |
| Beoordelingsrichting | Deelnemers zochten eerst naar problemen | Het dashboard moet aandachtspunten prioriteren, niet alle claims gelijk presenteren |

## Samengevoegde inhoudelijke feedback

- Toon waarschuwingen en claims die controle nodig hebben vóór algemene documentindicatoren.
- Geef per claim of onderdeel aan waarom controle nodig is en wat de analist vervolgens kan doen.
- Sorteer aandachtspunten op urgentie of laagste score.
- Gebruik begrijpelijke namen voor inhoudelijke dimensies, waaronder correctheid, brononderbouwing en volledigheid.
- Behoud scores als onderbouwing, maar maak ze niet de primaire beslisroute en presenteer ze niet als bewijs dat een claim correct is.
- Laat expliciet zien dat een ontbrekend bronvoorstel geen bewijs van onjuistheid is.
- Maak menselijke controle verplicht voor beslissingsrelevante creditclaims.
- Ondersteun later annotaties, claimcategorieën en vergelijking tussen samenvattingen of modellen.
- Onderbouw technische evaluaties met gelabelde data en rapporteer afzonderlijk hoe correctheid, groundedness en completeness worden vastgesteld.

## Ontwerpbesluiten voor iteratie 5

| Testbevinding | Ontwerpbesluit | Doel |
|---|---|---|
| Gebruikers willen eerst weten wat mogelijk fout is | Bovenaan verschijnt een taakgerichte status met het aantal te controleren claims | Directe prioritering van werk |
| Niet iedereen ontdekte dat tekst klikbaar was | Een zichtbare legenda, instructiebalk en blijvend gekleurde aandachtspunten worden toegevoegd | Betere vindbaarheid van broncontrole |
| Documenttitels en hoofdstukkoppen zijn geen inhoudelijke claims | Koppen worden op basis van tekststructuur en typografie uitgesloten van markering, broncontrole en metriekberekening | Voorkomen dat navigatie- en opmaakelementen als onbevestigde claims worden behandeld |
| Claims zonder bron moeten opvallen | Claims zonder bronvoorstel krijgen een oranje markering; gevonden kandidaten krijgen een subtiele blauwe markering | Aandacht sturen zonder onjuistheid te claimen |
| Algemene percentages boden weinig handelingsperspectief | Rechterpaneel wordt een gesorteerde werklijst met aandachtspunten | Van documentscore naar controlehandeling |
| Scores moeten soms zichtbaar blijven | Technische indicatoren worden secundair en inklapbaar weergegeven | Transparantie zonder scoregedreven tunnelvisie |
| Pop-up werd via de achtergrond gesloten | Klikken buiten het informatievenster sluit het venster | Aansluiten op verwacht gedrag |
| Analisten willen bevindingen vastleggen | Per geselecteerde claim komt een notitieveld met lokale conceptstatus | Voorbereiding op human-in-the-loop review |
| Splitter was nuttig maar slecht vindbaar | De handgreep blijft zichtbaar en krijgt een korte tooltip | Betere affordance |

## Belangrijke begrenzing

Het prototype gebruikt nog steeds woordoverlap om mogelijke bronpassages te vinden. Een bronvoorstel is geen verificatie van correctheid en geen bronvoorstel betekent niet automatisch dat een claim onjuist is. De termen **controle nodig** en **geen bronvoorstel** zijn daarom bewust gekozen. Correctness, groundedness en completeness mogen pas als gevalideerde scores worden getoond nadat de meetmethoden op betrouwbare gelabelde data zijn geëvalueerd.

## Hypothesen voor de volgende gebruikerstest

1. Minimaal 4 van 5 deelnemers herkennen zonder uitleg dat oranje claims gecontroleerd moeten worden.
2. Minimaal 4 van 5 deelnemers openen binnen één minuut een bronpassage vanuit de samenvatting of werklijst.
3. Minimaal 4 van 5 deelnemers kunnen uitleggen dat een ontbrekend bronvoorstel niet automatisch een fout betekent.
4. Minimaal 4 van 5 deelnemers beginnen bij de hoogst geprioriteerde aandachtspunten.
5. Alle deelnemers kunnen het informatievenster sluiten via de sluitknop, Escape of een klik buiten het venster.

## Voorgestelde testtaken

- “Bekijk het resultaat en vertel welk onderdeel u als eerste zou controleren.”
- “Controleer de bron van een claim zonder dat de onderzoeker aanwijst waar u moet klikken.”
- “Wat betekent de oranje markering? Is deze claim volgens het systeem onjuist?”
- “Leg een korte notitie vast bij een claim die nader onderzoek nodig heeft.”
- “Waar vindt u de technische percentages en waarom staan deze niet bovenaan?”

[Open prototype](prototype.html)

[Alle ontwerpiteraties](../README.md)
