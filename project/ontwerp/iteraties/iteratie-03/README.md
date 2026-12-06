# Ontwerpiteratie 03 — SummaryCheck

**Datum oorspronkelijke schets:** 27 november 2026  
**Status:** werkend HTML-concept met echte PDF-weergave en heuristische bronvoorstellen; formatief beoordeeld door Applied AI-medestudenten; validatie met financiële analisten nog niet uitgevoerd.

## Actuele schermopbouw — één dashboard (27 november 2026)

Het HTML-prototype is op basis van de aangeleverde referentieafbeelding **volledig opnieuw opgebouwd als één pagina**. De eerdere zijbalk en meerdere navigatiepagina's zijn verwijderd.

- **Bovenaan:** compacte keuze voor Rabobank, ING of ABN AMRO, plus uploads voor een eigen origineel rapport en samenvatting.
- **Linkerkolom:** de originele samenvattings-PDF wordt met PDF.js op een canvas gerenderd, zodat de oorspronkelijke typografie, tabellen, figuren en paginavormgeving behouden blijven. Daarboven ligt een transparante interactieve laag: tekstregels worden bij hover geel gearceerd en kunnen worden aangeklikt voor broncontrole.
- **Rechtsboven:** drie circulaire indicatoren, voor (1) aandeel onderzochte zinnen met een mogelijke bron, (2) zonder bronvoorstel, en (3) geschatte tekstreductie. De eerste twee worden berekend op maximaal 35 zinnen, niet op het hele document. Deze waarden zijn **geen juistheids-, correctheids- of vertrouwenspercentages**.
- **Rechtsonder:** mogelijke relevante passages uit het oorspronkelijke document, woordmarkeringen en een knop naar de bijbehorende pagina.
- **PDF-weergave:** opent boven dezelfde pagina in een modal, met paginabladeren en zoom. Er is geen tweede dashboardpagina.
- **Techniek:** PDF.js voor echte tekstextractie, semantisch niet-gevalideerde woordoverlap voor bronvoorstellen, browserinteractie zonder backend.

De aangeleverde afbeelding is een **layoutreferentie**; de getoonde voorbeeldpercentages worden niet gebruikt. Voordat twee documenten zijn geladen verschijnen placeholders in plaats van verzonnen resultaten.

**Status:** implementatie in de repository voltooid; end-to-end browsertest en stakeholdervalidatie nog uit te voeren.

## Aanleiding

De eerste handgetekende schets voorzag in een Rabobank-dashboard, uploadmogelijkheid, een samenvattingsvenster, cirkelvormige kwaliteitsindicatoren en markeringen van claims en brontekst. Daarnaast werden een LLM-judge en spaCy als mogelijke technische componenten genoemd.

In eerste instantie zijn scorecirkels en fictieve claims als demonstratie uitgewerkt. In de latere revisie van iteratie 03 zijn deze **uit het actuele HTML-prototype verwijderd** en vervangen door daadwerkelijk ingelezen PDF-documenten en automatisch gevonden mogelijke bronverwijzingen.

## Bestanden

| Bestand | Inhoud |
|---|---|
| [prototype.html](prototype.html) | Interactieve single-file HTML-interface voor echte PDF-upload, documentvergelijking, tekstextractie en bronvoorstellen |
| [Design-patterns-en-keuzes.md](Design-patterns-en-keuzes.md) | Historie en verantwoording van ontwerpkeuzes, inclusief verwijdering van fictieve scores en vervanging door echte documenten |

## Functionele onderdelen en revisiegeschiedenis

1. **Datasetkeuze (behouden):** ABN AMRO, ING of Rabobank, elk met een origineel v0-jaarverslag en een bijbehorende v0-samenvatting uit de repository.
2. **Lokale upload:** origineel en samenvatting afzonderlijk als PDF selecteren. De samenvatting verschijnt in haar originele PDF-opmaak.
3. **PDF-viewer (herzien):** het originele brondocument opent via de broncontrole in een modal met paginanavigatie en zoom. De eerdere zij-aan-zij viewer is verwijderd.
4. **Één dashboard:** links de originele gerenderde samenvattings-PDF met gele markering op hover en klikbare broncontrole; rechts drie cirkelindicatoren en daaronder kandidaat-bronpassages met een knop naar de oorspronkelijke PDF.
5. **Inhoudelijke documentgegevens:** werkelijk aantal PDF-pagina's, geschatte woordenaantallen op basis van PDF-tekstextractie en indicatieve tekstreductie.
6. **Bronverwijzingen:** een reeks zinnen wordt uit de echte samenvatting geëxtraheerd. De tool zoekt maximaal drie mogelijk relevante bronpagina's op basis van overeenkomst van betekenisvolle woorden en toont een tekstfragment.
7. **Navigatie naar bron:** een bronvoorstel opent de bijbehorende pagina van de originele PDF in een modal; overlappende woorden worden indicatief gemarkeerd.
8. **Menselijke beslissing (volgende fase):** het dashboard is nu bewust toegespitst op documentcontrole; een uitgewerkte vertrouwen/controleren/afwijzen-flow volgt als aparte ontwerpverbetering.

## Geen bewezen AI-evaluatie

De bronverwijzingen zijn **heuristische tekstmatches**. Ze kunnen een relevante bron aanwijzen, maar bewijzen **niet** dat de samenvattingsclaim feitelijk correct is. Er kan bijvoorbeeld een getal verkeerd zijn weergegeven, een ontkenning zijn weggelaten of een andere passage dezelfde termen bevatten. Ook is een ontbrekende match geen bewijs voor een onjuiste claim.

Er zijn geen fictieve betrouwbaarheidsscores meer in het actuele prototype. De drie ringindicatoren op het dashboard geven (a) het aandeel met een mogelijke bron, (b) het aandeel zonder bronvoorstel, voor maximaal de eerste 35 geëxtraheerde samenvattingszinnen, en (c) indicatieve tekstreductie weer. De procentuele tekstreductie is alleen een beschrijvende maat op basis van geëxtraheerde PDF-tekst. Een getoond percentage woordoverlap betreft geen gekalibreerde kans op juistheid.

Er is nog geen LLM-judge, spaCy-verwerking, semantische verificatie, OCR of formele evaluatiemethode geïntegreerd.

## Stijl en interactie

De visuele vormgeving volgt de aangeleverde referentiepagina's uit het Rabobank Annual Report 2025: een witte achtergrond, helderblauwe (soms cursieve) koppen, oranje kerncijfers en accenten, dunne scheidingslijnen en sobere rechthoekige panelen. Originele illustraties en foto's uit het rapport zijn niet overgenomen.

## Technische aanpak

De toepassing gebruikt Mozilla PDF.js via een vastgepinde externe CDN-versie (`3.11.174`). PDF-pagina's worden op canvas gerenderd; `getTextContent()` levert de te doorzoeken tekst. Lokale PDF's worden met `File.arrayBuffer()` geopend en niet naar een applicatieserver gestuurd. De publieke repository-PDF's worden op verzoek gedownload vanuit de repository. Selecties en beslissingen worden bij opnieuw laden niet bewaard.

De bronindex wordt in de browser opgebouwd; het uitlezen van omvangrijke rapporten kan merkbaar tijd kosten. Gescande documenten zonder tekstlaag zijn niet goed doorzoekbaar zonder OCR. Netwerktoegang is nodig om PDF.js en bestaande repositorydocumenten op te halen.


## Visuele revisie: analyseoverzicht volgens de schets (27 november 2026)

De aangeleverde detailfoto van de oorspronkelijke schets toont links een samenvattingspaneel, rechts cirkelindicatoren voor beoordelingsdimensies en daaronder een broncontrole met geel gemarkeerde tekst. Deze schermcompositie is in de bestaande \`prototype.html\` toegevoegd onder het navigatieonderdeel **Analyseoverzicht**.

De visuele ringvorm is behouden, maar de inhoud is opzettelijk herzien: percentages voor *Correct*, *Match* of een algemene juistheid zijn niet beschikbaar zonder onafhankelijke validatie. De ringindicatoren tonen daarom uitsluitend herleidbare technische of beschrijvende grootheden. De gebruiker kan op een samenvattingszin klikken, kandidaatpassages zien en vanuit een bronvoorstel de originele PDF op de relevante pagina openen. Een tekstmarkering geeft woordoverlap aan, niet bewezen feitelijke ondersteuning.

**Onderzoeksvraag:** helpt deze combinatie van samenvatting, broncontrole en gespecificeerde indicatoren de analist bij het terugvinden van relevant bewijs zonder ten onrechte vertrouwen te wekken?

## Testplan en open vragen

- **Juistheid bronvoorstellen:** bepaal met menselijke referentieannotaties hoe vaak de relevante bronpagina in de top drie wordt gevonden.
- **False matches:** test expliciet gewijzigde bedragen, jaartallen, ontkenningen en numerieke tegenstrijdigheden.
- **Begrip:** controleer of analisten een woordoverlap-score onderscheiden van feitelijke juistheid.
- **UX:** test of analisten via een voorgestelde bronpagina sneller tot een onderbouwde beslissing komen dan zonder verwijzing.
- **Techniek:** test prestaties bij grote documenten, verschillende PDF-indelingen, mobiele schermen en ontbrekende netwerktoegang.

**Validatiestatus:** de code is opgeslagen in de repository, maar een volledige browsertest met de echte rapporten en een stakeholdervalidatie zijn nog niet gerapporteerd.

[Prototype openen](prototype.html) · [Design patterns en keuzes](Design-patterns-en-keuzes.md) · [Alle ontwerpiteraties](../README.md) · [Ontwerpdossier](../../README.md)

## Interactieherziening: originele PDF-opmaak en hovermarkeringen

De eerdere tekstlijst in de linkerkolom is vervangen door de **daadwerkelijke samenvattings-PDF** via PDF.js. Er is een paginabalk voor volgende/vorige pagina, paginanummer en zoom. De opmaak van de geüploade samenvatting blijft intact, inclusief tabellen en grafieken.

De browser bouwt met `getTextContent()` een transparante laag boven de gerenderde pagina. Zichtbare tekstregels worden waar mogelijk gekoppeld aan geëxtraheerde samenvattingszinnen op dezelfde PDF-pagina. **Bij hover** verschijnt een gele arceerbalk op de bijpassende tekstregel(s); **bij klikken** wordt in de rechterkolom de mogelijke bronpassage getoond.

**Beperking:** de hitboxen worden via PDF-tekstposities en heuristische matching bepaald. Bij complexe kolommen, tabellen, gesplitste tekstfragmenten en pagina's zonder tekstlaag kan een zin onvoldoende nauwkeurig worden gevonden of gedeeltelijk worden gemarkeerd. De originele PDF-pagina blijft wel zichtbaar. De markering zegt niets over de feitelijke correctheid van de zin.


## Aanpassing PDF-getrouwe weergave en hover (27 november 2026)

De linkerkolom rendert de **ongewijzigde oorspronkelijke samenvattings-PDF-pagina** via PDF.js op een canvas. De HTML maakt geen nieuwe lettertypen, koppen, tabellen of tekstalinea's van de PDF-inhoud. Dit is essentieel om de lay-out van de geleverde samenvatting te behouden.

De eerdere hover-implementatie koppelde een visuele tekstregel alleen aan een lange geëxtraheerde samenvattingszin wanneer een woordoverlapdrempel werd gehaald. Hierdoor verschenen op veel PDF-regels **geen gele hovermarkeringen**. Dat is herzien: PDF-tekstfragmenten worden nu met hun echte paginacoördinaten tot interactieve tekstregels gegroepeerd, onafhankelijk van vooraf geïdentificeerde lange claims. De gele markering verschijnt bij hover boven de gerenderde PDF; klikken stuurt de werkelijk geselecteerde tekst door naar de rechter broncontrole.

**Beperking:** meerdere kolommen, tekst in figuren, afwijkende PDF-tekstvolgorde en scans zonder tekstlaag kunnen nog tot ontbrekende of te brede tekstselecties leiden. Het PDF-beeld blijft wel intact. Deze wijziging is technisch geïmplementeerd, maar nog niet met een volledige browser-/stakeholdertest gevalideerd.

