# Geannoteerde bronnen

**Rabobank: projectopdracht en vragenronde [1, 2].** Primaire projectdocumentatie en schriftelijke antwoorden van de opdrachtgever. Beschrijven de financiële context, huidige werkwijze, gewenste kwaliteit en acceptatievoorwaarden. De antwoorden geven richting aan requirements, maar vertegenwoordigen geen steekproef van individuele eindgebruikers. De concrete koppeling staat in [Rabobank-QA](Rabobank-QA.md).

**Maynez et al.: brongetrouwheid en feitelijkheid [4].** Peer-reviewed ACL-onderzoek naar hallucinaties in abstractieve samenvattingen, met menselijke annotaties van modeluitkomsten op de XSum-taak. De auteurs constateren dat vloeiende samenvattingen informatie kunnen introduceren die niet door de bron wordt ondersteund. De nieuwscontext verschilt van financiële jaarverslagen; resultaten zijn niet rechtstreeks overdraagbaar. Deze bron motiveert het onderscheid tussen bronmatch, feitelijke juistheid en menselijke verificatie.

**Fabbri et al.: SummEval [5].** Peer-reviewed evaluatiestudie waarin automatische samenvattingsmetrieken worden vergeleken met menselijke beoordelingen op meerdere kwaliteitsdimensies. De studie ondersteunt het onderscheiden van consistentie, coherentie, vloeiendheid en relevantie. De mate waarin deze evaluatie correspondeert met financiële materialiteit moet afzonderlijk onderzocht worden. Binnen SummaryCheck onderbouwt de bron afzonderlijke kwaliteitsindicatoren (F4, F9), niet één algemene vertrouwensscore.

**Kryściński et al.: feitelijke consistentie [6].** Peer-reviewed EMNLP-onderzoek naar automatische feitelijke verificatie, waarbij een model zowel consistentie beoordeelt als relevante tekstfragmenten aanwijst. De aanpak gebruikt geconstrueerde trainingsexemplaren en moet worden getoetst op realistische financiële fouten. De bron ondersteunt claimgerichte broninspectie (F3, F5), maar valideert de huidige woordoverlapmethode niet.

**Lewis et al.: Retrieval-Augmented Generation [3].** Peer-reviewed NeurIPS-bijdrage over combinatie van retrieval uit een externe kennisbron met generatieve modellen voor kennisintensieve NLP-taken. De aanpak maakt relevante informatie beschikbaar voor generatie, maar garandeert niet dat de opgehaalde passages volledig of correct zijn. Binnen SummaryCheck vormt RAG de technische achtergrond van het bestaande rapportageproces en de beoogde bronselectie; retrieval en inhoudelijke beoordeling worden afzonderlijk geëvalueerd.

**Parasuraman en Riley: gebruik en misbruik van automatisering [8].** Wetenschappelijk conceptueel kader voor onjuist gebruik, niet-gebruik en misbruik van automatisering. Het kader maakt duidelijk waarom prestatie en menselijk vertrouwen niet los van elkaar kunnen worden beschouwd. Het is niet specifiek voor financiële LLM-evaluatie. Toepassing: voorkomen dat positieve indicatoren de zelfstandige controle van de analist vervangen (E1–E3).

**AVG, artikel 5 [11].** Primaire juridische bron over beginselen voor verwerking van persoonsgegevens, waaronder doelbinding, minimale gegevensverwerking en opslagbeperking. Dit is geen empirische studie. Binnen het project vormt de bron een randvoorwaarde voor toekomstige verwerking van vertrouwelijke dossiers (E4). De pilot met openbare documenten bewijst geen naleving in productie.

**Amershi et al.: Human-AI Interaction [9].** Peer-reviewed CHI-bijdrage met achttien ontwerprichtlijnen voor interactie met AI. De richtlijnen zijn algemeen en moeten contextueel worden toegepast. G2 en G11 ondersteunen de uitleg van prestaties en berekeningen; G4 motiveert beoogde rolgerichte informatievoorziening. De richtlijnen onderbouwen ontwerpkeuzes, maar bewijzen geen effect bij Rabobank-analisten.

**Liu et al.: G-Eval [7].** Peer-reviewed EMNLP-onderzoek naar LLM-gebaseerde evaluatie van samenvatting en dialoog met vergelijking tegen menselijke beoordelingen. De auteurs bespreken ook mogelijke beoordelingsbias. De aanpak ondersteunt onderzoek naar LLM-as-a-judge, maar de overeenstemming met menselijke financiële beoordelaars moet op een onafhankelijke testset worden vastgesteld.

**Parasuraman et al.: automatiseringsniveaus [10].** Wetenschappelijk model dat automatisering onderscheidt naar informatieverzameling, analyse, besluitselectie en uitvoering. Het model ondersteunt het expliciet verdelen van taken tussen mens en systeem. Het niveau voor besluitselectie zegt niet automatisch iets over de overige taken en vormt geen gemeten vertrouwensniveau. Toepassing: menselijke eindbeslissing en beoogde ondersteunende aanbeveling.

**Google PAIR [12].** Praktijkgerichte ontwerpgids voor mensgerichte AI. Progressive disclosure ondersteunt het stapsgewijs aanbieden van details. De gids levert ontwerpkennis, geen onafhankelijke meting voor dit prototype. Toepassing: twee gebruiksfasen en informatieknoppen.

**Nielsen [13].** Algemene usabilityheuristieken voor interactieontwerp. Foutpreventie, gebruikerscontrole en flexibiliteit ondersteunen de documentmismatchwaarschuwing en verstelbare werkruimte. De heuristieken zijn geen vervanging voor taakgebaseerde gebruikerstesten.

**W3C Window Splitter [14].** Technische interactierichtlijn voor verstelbare panelen met onder meer toetsenbordbediening. Toegepast op de scheiding tussen samenvatting en evaluatie. Implementatie van het patroon is geen bewijs van volledige toegankelijkheid.

**SummaryCheck-ontwerpdossier [15].** Intern projectbewijs voor waardepropositie, ontwerpvarianten, feedback en iteraties. Het dossier maakt de herkomst van ontwerpbeslissingen traceerbaar, maar is geen onafhankelijke wetenschappelijke bron.

---
[Ontwerp- en ethiekreview](https://github.com/wanderwerkhoven-afk/multiview-pose-estimation/blob/main/projects/SummeryCheck/OntwerpEthiekReview_B2_Group4.tex) · [Terug naar wikidossier](README.md)
