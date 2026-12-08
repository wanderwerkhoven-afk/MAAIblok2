# Voorgestelde monitoring- en interventiecriteria

Deze voorwaarden zijn ontwerpvoorstellen voor vervolgvalidatie en eventuele productie, geen reeds overeengekomen Rabobank-procedures. De proceseigenaar stelt samen met analisten, engineers en verantwoordelijke privacy- en beveiligingsfuncties de drempels, escalatieroute, bevoegdheden en evaluatiefrequentie vast vóór operationeel gebruik. Registreer per evaluatie de modelversie, documenttype, foutcategorie, ernst en afhandeling binnen de goedgekeurde gegevensomgeving.

**Voorgestelde monitoring, interventie en verantwoordelijke rol.**

| Aspect | Meetwijze / signaal | Interventie en verantwoordelijkheid |
| --- | --- | --- |
| Gemiste materiële fouten of omissies (F5–F7) | Recall per foutklasse op onafhankelijk gelabelde gevallen; iedere gemiste materiële fout afzonderlijk beoordelen (T02,T03,T07). | Analist escaleert; engineer onderzoekt oorzaak. Bij systematische of ernstige missers automatische beoordeling opschorten voor getroffen gevallen tot hervalidatie. |
| Onterechte signaleringen (F5) | Precision, FDR en extra controlelast per foutklasse (T01,T06). | Analist en engineer herzien foutclassificatie of drempels indien afgesproken grens wordt overschreden; controleer opnieuw op gemiste fouten. |
| Instabiele scores (F8,F9) | Vijf identieke runs; standaarddeviatie en wisselende labels (T11). Voorgestelde grenzen: SD boven 0,15 of wisselend oordeel. | Engineer markeert uitkomsten instabiel; geen zelfstandig positieve beoordeling; herhaal en valideer vóór verder gebruik. |
| Verkeerde scoreweergave (F4,F9) | Vergelijk berekende en weergegeven waarden, labels en ontbrekende waarden (T13). | Bij afwijking scorepublicatie opschorten; engineer corrigeert en toetst opnieuw. |
| Onvoldoende bewijs (E2,E3) | Aandeel niet-verifieerbare claims en correctheid van bronkoppelingen (T04,T06). | Analist zoekt aanvullende bron of stelt oordeel uit; ontbrekend bewijs nooit positief classificeren. |
| Gebruik en vertrouwen (E1,E2,O1) | Zelfstandig vinden, correcte interpretatie, passende vervolgactie en controlelast per rol (T09). | Bij onterechte acceptatie of onvoldoende taakbegrip interface of instructie aanpassen en opnieuw toetsen vóór uitbreiding. |
| Technische uitval (E3) | Mislukte extractie, onvolledige evaluaties en foutmeldingen (T05). | Geen scorecard; analist kiest herstel of handmatige beoordeling. Beheerder analyseert incident en herstelt dienst. |
| Gegevensbescherming (E4,O4) | Ongeautoriseerde gegevensstromen, toegang of gebruik (T10,T14). | Stop getroffen gegevensverwerking; escaleer naar verantwoordelijke organisatorische functies. Hervat uitsluitend na goedkeuring. |

De voorgestelde monitoring sluit aan bij Rabobanks wens om ernstige missers, herhaalbaarheid en menselijke beoordelingen te vergelijken (B3.3, B6.1–B6.5), en de interne Usage-fase waarin gebruik, prestaties en toegevoegde waarde worden gevolgd (B8.2). Periodieke beoordeling en hervalidatie na model- of proceswijzigingen zijn voorwaarden voor een beheerste uitbreiding; de huidige pilot levert hiervoor geen productiegegevens.

---
[Ontwerp- en ethiekreview](https://github.com/wanderwerkhoven-afk/multiview-pose-estimation/blob/main/projects/SummeryCheck/OntwerpEthiekReview_B2_Group4.tex) · [Terug naar wikidossier](README.md)
