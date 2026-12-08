# Uitwerking requirements en acceptatiecriteria

De onderstaande toetscriteria operationaliseren de requirements uit hoofdstuk III. De pilotdrempels zijn voorstellen, geen overeengekomen normen.

**Requirements, herkomst, prioritering en voorgestelde acceptatiecriteria. Test-ID's verwijzen naar het testdossier.**

| ID | Eis | MoSCoW | Bron | Acceptatiecriterium / test |
| --- | --- | --- | --- | --- |
| F1 | PDF-documentpaar verwerken | Should | [1] | Opent origineel en samenvatting van alle vijf voorgestelde openbare testdocumentparen. (T08) |
| F2 | Originele opmaak en paginering behouden | Could | [2] | Originele opmaak, tabellen en figuren komen overeen met de PDF; bronpaginering wordt getoetst via F3. (T08) |
| F3 | Bronverwijzing per claim | Should | [2, 6, 3] | Alle bronlinks openen de juiste pagina; voorgestelde recall@3 $\geq$ 90% op gelabelde claims met bekende bron. Bronloze claims tonen onvoldoende bewijs. (T01,T06) |
| F4 | Correcte evaluatiematrix | Must | [2, 5] | Alle weergegeven waarden komen overeen met de berekende metriekuitkomsten, inclusief labels, schaal en ontbrekende waarden; geen misleidende totaalscore. (T09,T13) |
| F5 | Feitelijke verificatie | Should | [2, 6] | Meet precision, recall en FDR per foutklasse op onafhankelijke gelabelde claims; vooraf afgesproken grenswaarden en gemiste materiële fouten bepalen acceptatie. (T01,T02,T04,T06) |
| F6 | Numerieke controle | Should | [2] | Alle vooraf ingevoegde materiële bedrag-, percentage-, periode- en eenheidsfouten in de pilotset worden gesignaleerd; rapporteer ook foutpositieven. (T02,T03) |
| F7 | Volledigheidscontrole | Should | [2, 1] | Meet recall op materiële omissies uit een door analisten vastgestelde checklist; acceptatie volgens vooraf overeengekomen grenswaarde. (T07) |
| F8 | Stabiliteit van evaluaties | Could | [2] | Vijf identieke runs per casus; rapporteer score-SD en labelovereenkomst. Voorstel: SD $\leq$ 0,05 op genormaliseerde scores; SD $>$ 0,15 of wisselend oordeel markeren als instabiel. Leg definitieve grens vooraf vast. (T11) |
| F9 | Totstandkoming evaluatiemetrieken | Must | [1, 2, 5, 6] | Voor iedere metriek zijn definitie, formule, input en beperkingen vastgelegd; berekening komt overeen met onafhankelijke referentieberekeningen en wordt getoetst op gelabelde voorbeelden. (T13) |
| E1 | Menselijke eindbeslissing | Must | [2, 9, 10] | Geen automatische acceptatie; analist kan aanbevelingen negeren. Voor productie: bestaande seniorreview behouden, bevoegdheden en escalatie bij twijfel vastleggen en met proceseigenaar toetsen. (T09,T14) |
| E2 | Transparantie van evaluatie | Must | [2, 9] | Elk oordeel toont bron of ontbrekend bewijs, methode en beperking; gebruiker interpreteert de status correct. (T01,T04,T06,T09) |
| E3 | Onzekerheid en foutafhandeling | Must | [2, 8] | Ontbrekend bewijs en technische fouten krijgen onderscheidende statussen en nooit een positieve beoordeling. (T04,T05) |
| E4 | Gegevensbescherming | Must | [2, 11] | Pilot: uitsluitend openbare documenten; geen vertrouwelijke data naar externe diensten. Productie: gegevensstromen en classificatie vastleggen, bij persoonsgegevens rechtsgrond, doelbinding en minimale verwerking onderbouwen; autorisaties, beveiliging, bewaartermijn en verwijdering toetsen. Geen ingebruikname zonder organisatorische goedkeuring. (T10,T14) |
| E5 | Correctie en feedback | Could | [9, 2] | Analist kan een automatisch oordeel betwisten en een fouttype met toelichting registreren. (T09) |
| O1 | Begrijpelijke bediening | Should | [2, 9] | Minimaal 80% van de pilotgebruikers vindt zelfstandig de bron en interpreteert de status correct. (T09) |
| O2 | Herleidbare evaluaties | Could | [2] | Vijf herhaalde runs registreren document-ID, modelversie, prompt/configuratie en uitkomst; vergelijk versies op dezelfde testset. (T11) |
| O3 | Gezamenlijke acceptatiecriteria | Should | [2] | Analisten en engineers leggen vóór onafhankelijke validatie fouttaxonomie, referentielabels, drempels en zwaardere weging van gemiste materiële fouten vast. (T12) |
| O4 | Organisatorische integratievoorbereiding | Should | [2] | Leg aansluiting op RAG en reviewproces, proceseigenaarschap, beheer, modelupdates en escalatie vast; laat haalbaarheid en verantwoordelijkheden beoordelen door Rabobank vóór productie. (T14) |

---
[Ontwerp- en ethiekreview](https://github.com/wanderwerkhoven-afk/multiview-pose-estimation/blob/main/projects/SummeryCheck/OntwerpEthiekReview_B2_Group4.tex) · [Terug naar wikidossier](README.md)
