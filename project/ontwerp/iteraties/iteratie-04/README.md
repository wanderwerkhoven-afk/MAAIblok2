# Ontwerpiteratie 04 — SummaryCheck

**Status:** geïmplementeerd ontwerpconcept; browser- en doelgroeptest nog uit te voeren.

## Aanleiding: formatieve peer-evaluatie
Medestudenten gespecialiseerd in Applied AI beoordeelden iteratie 3. Hun feedback is hieronder vertaald naar ontwerpwijzigingen; dit is geen validatie door Rabobank-analisten.

| Feedback | Ontwerpbesluit | Onderbouwing |
|---|---|---|
| PF-01: veel scrollen | Compact desktopoverzicht; PDF en bronlijst scrollen intern indien nodig | Progressive disclosure, Google PAIR |
| PF-02: verschillende gebruikers | Business Analyst (standaard) en AI Engineer; gedeelde analyse, verschillende informatiediepte | Amershi G4 |
| PF-03: documenten van verschillende bedrijven | Indicatieve herkenning Rabobank, ING, ABN AMRO uit bestandsnaam en eerste twee pagina's; bij mismatch blokkeren, bij onbekend handmatig bevestigen | Error prevention |
| PF-04: uitleg metrieken | Info-knoppen met definitie, berekening en beperkingen; technische modus toont teller/noemer, drempels en onderzochte zinnen | Amershi G2/G11, Google PAIR |

[Open prototype](prototype.html)

## Verstelbare schermindeling — Window Splitter
De verticale scheiding tussen samenvatting en evaluatie/broncontrole volgt het Window Splitter-interactiepatroon van W3C WAI-ARIA APG. De scheidingslijn blijft subtiel zichtbaar; de blauwe handgreep verschijnt bij hover, toetsenbordfocus of slepen en blijft zichtbaar bij touch. De gebruiker bepaalt de paneelbreedte (30–70%), met pijltjestoetsen als alternatief en dubbelklik voor herstel. Dit ondersteunt Nielsen-heuristieken 3 (gebruikerscontrole) en 7 (flexibiliteit), terwijl contextuele zichtbaarheid visuele drukte beperkt. Toets of gebruikers de handgreep zelfstandig ontdekken en beide panelen leesbaar blijven; volledige toegankelijkheidsvalidatie is nog niet uitgevoerd.

Bron: [W3C Window Splitter Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/windowsplitter/).

## Scope
De bestaande PDF.js-viewer, lokale uploads en heuristische bronzoekfunctie blijven behouden. De indicatoren zijn géén feitelijke correctheids- of volledigheidsscores. Technische evaluatiemetrieken en modelvergelijking zijn nog niet geïntegreerd. De bedrijfscontrole is beperkt tot drie bekende ondernemingen; overeenkomende namen garanderen geen juiste documentversie.

## Voorgestelde tests
- Desktop 1440×900 en 1366×768: hoofdpanelen zichtbaar zonder paginascroll; PDF-zoom, bronlijst en mobiel mogen intern of normaal scrollen.
- Wissel gebruikersmodus en controleer identieke onderliggende resultaten.
- Test Rabobank/ING mismatch, onbekende namen, ontbrekende tekstlaag en correct paar.
- Laat deelnemers uitleggen wat bronvoorstel, geen voorstel en tekstreductie betekenen en waarom deze geen feitelijke juistheid aantonen.

## Bronnen
- [Amershi et al., Guidelines for Human-AI Interaction (2019)](https://www.microsoft.com/en-us/research/project/guidelines-for-human-ai-interaction/)
- [Microsoft HAX G4](https://www.microsoft.com/en-us/haxtoolkit/guideline/show-contextually-relevant-information/)
- [Microsoft HAX G2](https://www.microsoft.com/en-us/haxtoolkit/guideline/make-clear-how-well-the-system-can-do-what-it-can-do/)
- [Microsoft HAX G11](https://www.microsoft.com/en-us/haxtoolkit/guideline/make-clear-why-the-system-did-what-it-did/)
- [Google PAIR, People + AI Guidebook patterns](https://pair.withgoogle.com/guidebook-v2/patterns)
- [Nielsen, 10 usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)

[Alle ontwerpiteraties](../README.md)
