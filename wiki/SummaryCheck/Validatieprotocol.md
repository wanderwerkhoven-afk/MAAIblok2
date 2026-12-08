# Gepland validatieprotocol

**Status en doel.** Een exploratieve gebruikerstest is uitgevoerd; de onderstaande formele taakgebaseerde validatie staat nog gepland. Doel is vaststellen of het dashboard broninspectie en passende beslissingen ondersteunt zonder overmatig vertrouwen. Het protocol beschrijft voorgestelde tests, geen resultaten.

**Uitvoering.** Gebruik openbare financiële documenten met vooraf door beoordelaars vastgelegde bronpassages, materiële fouten en omissies. Leg prototypeversie, deelnemerrol, document-ID, taak en setting vast. Vergelijk waar mogelijk handmatige controle met dashboardondersteuning op dezelfde moeilijkheidsgraad, met gescheiden casussen om leereffecten te beperken. Vraag deelnemers hardop te motiveren waarom zij een claim wel of niet vertrouwen. Bewaar geen vertrouwelijke klantgegevens.

**Vooraf vastgelegde testscenario's; alle tests nog uit te voeren.**

| ID | Situatie | Verwachte uitkomst / registratie | Eis |
| --- | --- | --- | --- |
| T01 | Ondersteunde claim | Correcte bron aanwijzen, betekenis controleren. | F3, F5 |
| T02 | Verkeerd cijfer | Materiële fout signaleren en bron aanwijzen. | F5, F6 |
| T03 | Verkeerde periode of eenheid | Afwijking herkennen en specificeren. | F6 |
| T04 | Onvoldoende bewijs | Onzekerheid herkennen; geen automatische conclusie. | F5, E3 |
| T05 | Technische uitval | Fout onderscheiden van inhoudelijke beoordeling; herstelroute kiezen. | E3 |
| T06 | Veel woordoverlap, andere betekenis | Bron inhoudelijk controleren en afwijking herkennen. | F3, F5 |
| T07 | Materiële omissie | Ontbrekende informatie signaleren op basis van originele bron. | F7 |
| T08 | Documentpaar en bronpagina | Beide documenten leesbaar; correcte bronpaginering. | F1, F2 |
| T09 | Indicatorinterpretatie en besluit | Zelfstandig bron vinden, betekenis uitleggen en passende actie kiezen. | F4, E1, E2, E5, O1 |
| T10 | Privacy en gegevensstromen | Alleen openbare testdata; toekomstige verwerking afzonderlijk toetsen. | E4 |
| T11 | Herhaalde evaluatie | Vijf identieke runs; scorevariatie en labelovereenkomst rapporteren. | F8, O2 |
| T12 | Acceptatiecriteria | Analisten en engineers leggen fouttaxonomie, labels en drempels vooraf vast. | O3 |
| T13 | Metriekberekening | Onafhankelijke berekening vergelijken met alle weergegeven waarden, labels en ontbrekende waarden. | F4, F9 |
| T14 | Productievoorbereiding | Proceseigenaar en verantwoordelijke beheerders toetsen integratie, bevoegdheden, escalatie, gegevensstromen en beveiliging. | E1, E4, O4 |

**Analyse.** Registreer taaksucces, broninspectie, tijd, gemiste materiële fouten, onterechte signaleringen en uitleg van onzekerheid. Bereken retrieval-recall en classificatiematen uitsluitend op vooraf gelabelde gevallen. Rapporteer resultaten per deelnemerrol en foutcategorie, inclusief aantallen en afwijkende observaties. Acceptatiedrempels in Tabel [ontwerpeisen](https://github.com/wanderwerkhoven-afk/multiview-pose-estimation/blob/main/projects/SummeryCheck/OntwerpEthiekReview_B2_Group4.tex) zijn voorstellen en worden vóór de onafhankelijke toets met de opdrachtgever bepaald.

**Registratieformulier.** Per poging worden vastgelegd: geanonimiseerde deelnemercode, rol, setting, prototypeversie, scenario-ID, bronreferentie, verwachte actie, feitelijke actie, tijd, taakresultaat, interpretatie en observaties. Het machineleesbare scenario-overzicht staat in **bewijs/testscenarios.csv** in de projectrepository. Voor deze formele scenario's zijn nog geen resultaten geregistreerd.

---
[Ontwerp- en ethiekreview](https://github.com/wanderwerkhoven-afk/multiview-pose-estimation/blob/main/projects/SummeryCheck/OntwerpEthiekReview_B2_Group4.tex) · [Terug naar wikidossier](README.md)
