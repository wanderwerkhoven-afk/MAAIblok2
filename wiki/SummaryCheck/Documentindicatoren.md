# Voorlopige documentindicatoren: operationalisering

De huidige indicatoren zijn beschrijvende zoek- en documentstatistieken. Zij zijn niet de definitieve kwaliteitsmetrieken van F4 en F9. De prototypecode bevat de feitelijke rekenwijze; onderstaande definities beschrijven de weergave.

**Definities, interpretatie en beperkingen van de huidige documentindicatoren.**

| Indicator | Berekening | Interpretatie en risico |
| --- | --- | --- |
| Bronvoorstel | $100n_{\mathrm{match}}/n$, waarbij $n$ maximaal 35 geselecteerde samenvattingszinnen betreft. | Aandeel met heuristisch bronvoorstel. Een match kan inhoudelijk onjuist zijn. |
| Geen voorstel | $100(n-n_{\mathrm{match}})/n$. | Complement van bronvoorstel. Geen bewijs van hallucinatie; parafrasering kan worden gemist. |
| Tekstreductie | $100(1-W_s/W_o)$, met $W_s$ en $W_o$ de geëxtraheerde woordenaantallen van samenvatting en origineel. | Relatieve lengtevermindering. Geen dekking van materiële inhoud; PDF-extractie kan afwijken. |

Bij ontbrekende noemer is geen geldige waarde beschikbaar. Een onafhankelijke toets van berekeningen en inhoudelijke metrieken blijft onderdeel van F9.

---
[Ontwerp- en ethiekreview](https://github.com/wanderwerkhoven-afk/multiview-pose-estimation/blob/main/projects/SummeryCheck/OntwerpEthiekReview_B2_Group4.tex) · [Terug naar wikidossier](README.md)
