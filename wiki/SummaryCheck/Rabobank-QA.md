# Opdrachtgeveronderzoek: schriftelijke Q&A

**Onderzoeksbron en afbakening.** De eerste schriftelijke vragenronde met Rabobank is vastgelegd in **Q&A Round 1: Consolidated student questions**, Case B, pp. 1–7 [2]. Het document bundelt teamvragen en antwoorden van de opdrachtgever. Team 4 heeft tien vragen ingebracht; deze zijn in de onderstaande matrix herleidbaar via de oorspronkelijke vraagcodes. De antwoorden zijn geparafraseerd en geordend naar ontwerpimplicatie. De vragenronde is geen individueel interview met een financieel analist en geeft geen bewijs voor gebruiksvriendelijkheid.

**Traceerbare analyse van de eigen Team 4-vragen en opdrachtgeverantwoorden.**

| Vraagcode / pagina | Vraagthema | Bevinding opdrachtgever | Ontwerpimplicatie |
| --- | --- | --- | --- |
| T4-Q1; B1.1, p. 1 | Huidige werkwijze | Analisten verzamelen informatie uit omvangrijke klantdossiers; senior analisten beoordelen de rapportage. Bronnen worden bij twijfel geraadpleegd. | Broninspectie (F3); bestaande review behouden (E1). |
| T4-Q2; B1.3, pp. 1–2 | Huidige kwaliteitsproblemen | Informatie kan onduidelijk of te uitvoerig zijn; cijfers zijn lastig te vertrouwen; volledigheidscontrole is nog niet vastgesteld. | Afzonderlijke cijfer- en volledigheidscontrole (F6, F7). |
| T4-Q3; B3.2, p. 3 | Ernst van fouten | Numerieke en objectieve fouten zijn bijzonder relevant; belang verschilt per onderwerp. Gelijke weging is voor het project een mogelijke vereenvoudiging. | Materiële fouten definiëren (F6, O3). |
| T4-Q4; B5.2, p. 4 | Onafhankelijke verificatie | Analisten gebruiken bronverwijzingen om betrouwbaarheid te beoordelen. | Bronlocatie en inspectie (F3). |
| T4-Q5; B5.3, p. 4 | Communicatie van onzekerheid | Labels voor tegenstrijdige en niet-verifieerbare claims; waar mogelijk tegenstrijdige bronpassage tonen. | Gescheiden statussen (F5, E3). |
| T4-Q6; B4.1, p. 4 | Rol van automatische evaluatie | Opdrachtgever nodigt het team uit te onderzoeken welke controles nodig zijn voor verdergaande automatisering. | Onderbouw taakverdeling (E1); geen veronderstelde toestemming voor autonomie. |
| T4-Q7; B4.3, p. 4 | Overmatig vertrouwen | Verwijzing naar B4.2: menselijke review is voorlopig nodig; voorkom afhankelijkheid van automatische uitkomsten. | Beperkingen en broncontrole (E1, E2). |
| T4-Q8; B6.6, p. 6 | Botsende belangen | Snelle review tegenover verificatie; toegang tot bewijs tegenover vertrouwelijkheid; engineers hebben herhaalbare metingen nodig. | Analistgerichte interface, gegevensbescherming, reproduceerbaarheid (O1, E4, O2). |
| T4-Q9; B5.1, p. 4 | Informatiehiërarchie | Eerst afzonderlijke kwaliteitsdimensies tonen; vervolgens verdieping naar afzonderlijke claims. | Evaluatiematrix en uitleg op aanvraag (F4, E2). |
| T4-Q10; B6.4, p. 5 | Acceptatievoorwaarden | Belangrijke fouten en omissies herkennen op ongeziene voorbeelden, bronverwijzingen geven, stabiele uitkomsten; productiegovernance valt buiten huidige opdracht. | Onafhankelijke validatie (F5–F9); productievoorwaarden onderscheiden (E4). |

**Aanvullende antwoorden van andere teams.** B1.2 beschrijft indexering en retrieval per rapportageparagraaf; B1.4 noemt gevoeligheid voor aantal claims, duplicaten, afgeleide berekeningen en lange context. B2.2 en B3.3 onderscheiden materiële weglatingen van tegenstrijdigheden en prioriteren gemiste ernstige fouten. B5.4 vraagt begrijpelijke interpretatie van hoge en lage scores. B6.1–B6.2 stellen vergelijking met menselijke beoordelingen en herhaalbaarheid voor, zonder bindende drempels. B7.1–B7.3 beschrijven openbare voorbeelddata, kunstmatig aangebrachte fouten, gebrek aan vertrouwelijke referenties en taalkeuzes. B8.1–B8.2 beschrijven afgeschermde modelverwerking en de interne fasering Intake, Exploration, Develop & Test en Usage. Deze antwoorden ondersteunen de verdere validatie en governance, maar zijn geen uitgevoerde productietoets.

**Beschikbaarheid.** Het volledige brondocument staat als **QA1 Rabobank answers Case B.pdf** in de projectmap <https://github.com/wanderwerkhoven-afk/multiview-pose-estimation/tree/main/projects/SummeryCheck>. De matrix onderscheidt onze interpretatie van de oorspronkelijke antwoorden. Hieronder volgt de volledige tekstregistratie van alle dertig geconsolideerde vragen en antwoorden in de oorspronkelijke taal. De twee oorspronkelijke illustraties bij B1.2 en B1.5 staan in het genoemde brondocument; de tekst is overgenomen met aangepaste regelafbrekingen.

## B1. Current process

**B1.1 What does an analyst's workflow look like, from receiving a financial document to forming a judgement? How are summaries used and checked, and at which moments does the analyst go back to the original document? T4-Q1, T9-Q1, T9-Q2**
**Antwoord Rabobank:** The analyst gets a folder dump of all information from a client, for which they then must manually go through hundreds of pages to find the info they require. They then manually fill in each chapter with the required information, based on process, experience and client information. After the first analyst has created the report (summary) it gets reviewed by senior analysts. Good to note that there is no original report that is summarised but more a folder full of pdf, excel and word files. These source files are referenced when something is unclear.

**B1.2 How are financial documents currently summarised? Are long documents given to the LLM in full or split into sections first? T8-Q2, T8-Q6**
**Antwoord Rabobank:** The input files are indexed and chunked in a RAG system, to then be retrieved by our service where each output section (a paragraph) will generate its text based on the query response chunks for that section. See also the diagram from the presentation shared with you:

**B1.3 What problems do analysts currently experience when assessing AI-generated summaries (time, missing information, wrong figures, unclear wording, tracing sources)? T4-Q2**
**Antwoord Rabobank:** We see that information is either unclear or overly exhaustive. When calculations or financial numbers are required, it is also difficult to trust the outcome, without being experienced with the client data. We currently have not set clear completeness checks to assess missing

 information, which is planned to be implemented. Looking forward to your suggestions how to apply this.

**B1.4 What limitations have you found in the current spaCy + LLM-as-a-judge approach, and which error types does it miss? T8-Q8**
**Antwoord Rabobank:** For the claims-based LLM-as-a-judge metric (extracting claims from the summary first and then evaluating whether they are in the context):
 \textbullet{} We found that the number of claims specified in the target_n had a huge impact on the eventual scores. If too many claims are generated, then a lot of irrelevant aspects are included in the evaluation. If too little, then important parts of the summary may be missed
 \textbullet{} We realized it is important to distinguish between missing claims, and claims that are directly contradicted in a summary.
 \textbullet{} When it comes to the claims, it was better to focus on objective statements rather than subjective statements
 \textbullet{} We also found that some extra filtering and deduplication may be needed after initially generating claims. Now there are sometimes very similar or overlapping claims being generated.
 \textbullet{} The evaluation sometimes had a hard time comparing claims when they were induced or abstracted in some way – e.g., the source says ‘the company is able to pay off 2 million of their 6 million loan’ and the summary says they are able to pay ‘33% of their loan’ (simplified example)
 \textbullet{} The evaluation also sometimes failed when the text that the claim should be matched to is very long. Perhaps first the most similar chunks from the document would need to be retrieved For the deterministic approach with spaCy, the challenge could be that it is not as good at recognizing two entities that are the same, but just with different names or using synonyms.

**B1.5 Do you currently use thresholds a summary must meet before it is considered reliable? T8-Q9**
**Antwoord Rabobank:** We do not. However we do give users some suggestions to set thresholds themselves if they want to, depending on their requirements and risk tolerance. For example, let’s say they only care about not having ‘bad’ texts above the thresholds. In that case they could have a human label summaries as ‘good’ and ‘bad’ and then set the threshold such so that only x% of the texts above the threshold are bad. This is controlling the false discovery rate (FDR) or, more precisely, ensuring a precision of 95% above the threshold. The most pragmatic approach is to do this empirically in the following way: By ranking all texts on the metric scores from low to high and calculating precision for a range of different thresholds, one can select the lowest threshold where a precision of 95% is reached. See for example the following diagram, where the black line shows how the precision increases as the threshold is set at higher metric scores.

## B2. What makes a good summary

**B2.1 Which properties must a good financial summary have? Besides factual correctness and completeness, which quality dimensions matter? T9-Q3, T9-Q4**
**Antwoord Rabobank:** This varies per chapter, but the tone of voice, length of output and alignment between paragraphs. Making sure they all say the same story. So, avoid that 4/5 paragraphs say “go left” and the 5th says “go right” Also think about metrics such as consistency, we need to know that every time we run the same client, we get the same output. We know that LLM’s have some variance, but how should we manage this?

**B2.2 When is a summary sufficiently complete? T9-Q5**
**Antwoord Rabobank:** You could consider a summary as sufficiently complete if it covers the source information that could change the analyst’s judgement. Use the topics provided for the summary type as a starting checklist. For each relevant topic, one could check that the summary preserves the key facts and any caveats that affect their interpretation. Points that are missing should be considered separately from contradictions, since a summary could be entirely correct and still missing important information.

## B3. Errors and their severity

**B3.1 Which error types occur (or do you expect), and which are most frequent? T8-Q5, T9-Q6**
**Antwoord Rabobank:** We expect one mistake to be that financial reporting is wrong or based on the wrong numbers. Such as percentage growth of certain sector. How do we know this is based on the correct numbers.

**B3.2 Are all factual errors equally important, or should some error types or claims weigh more? Which are most critical for analysis and decision-making, and why? T4-Q3, T8-Q4, T8-Q5, T9-Q7**
**Antwoord Rabobank:** Usually errors in numbers or ‘objective’ statements will be considered the most critical for analysts. Next to that, certain topics are more important. For an illustration of the kind of topics that analysts will care about, we shared examples in the ‘prompt_topics’ excel file provided in the zipfile for specifically business description and sustainability summaries. However, for your purpose it would also be okay to assume for now that all factual errors are equally weighted, or to make it customizable to some extent such that a user could provide weights for certain topics.

**B3.3 Which is worse: a wrong summary that is approved (false negative) or a good summary that is rejected (false positive)? Why? T8-Q10, T9-Q16**
**Antwoord Rabobank:** In most cases, we expect false negatives to weigh more seriously than false positives, especially with a human-in-the loop system where a human can check or rewrite the summary if it is rejected. This is because a lot of documents in the bank (such as with credit reports) are used for critical decision making and it is important that the information is correct.

**B3.4 When should an error lead to *Block* and when to *Human Review*? T8-Q3**
**Antwoord Rabobank:** This could depend on the use-case, but likely in most cases all ‘block’ cases will also have to be reviewed by a human since all summaries that can not be generated automatically will need to be done by a human in some way. To make the distinction more practical, for any case where the summary is performing below some threshold (which could also be 100%) it would be most useful to mark what aspects of the summary were flagged, and then let a

 human decide whether to leave the summary as-is, adjust the summary in some way, or block it and write it themselves.

## B4. Human oversight and automation

**B4.1 What role should automatic evaluation play in the analyst's work? Which parts of checking may be automated, and which decisions must stay with the analyst? T4-Q6, T9-Q8**
**Antwoord Rabobank:** I would love to hear your vision on this. Imagine a world where the analyst is not there anymore. What kind of checks would you need to make sure all is covered?

**B4.2 Is human review always necessary? If not, under which conditions may an automatic assessment stand alone, and in which situations must a human always check? How should that review be set up so analysts can assess quickly and confidently? T2-Q1, T9-Q9, T9-Q10**
**Antwoord Rabobank:** Again, it would be great to imagine a situation where it is not needed. What then, what do we need? We see that a human review is needed FOR NOW... Also interested how to make human review easy as possible without the human being over-reliant on the output and getting lazy

**B4.3 What risks do you see in analysts over-relying on the system (unwarranted trust, missed errors, consequences for financial decisions)? T4-Q7**
**Antwoord Rabobank:** See end of previous answer

**B4.4 Is it desirable for the model to keep improving itself over time? If so, how should that be guided and monitored? T2-Q2**
**Antwoord Rabobank:** The model needs to be improving over time to combat data drift, model drift or model upgrades etc. Again, curious about your ideas on how to (auto) update model or tools aspects over time.

## B5. Presentation and verifiability

**B5.1 What should an analyst see first after an automatic check, and which details can sit one level deeper? T4-Q9, T9-Q11**
**Antwoord Rabobank:** Probably most useful is first to know the performance on the different aspects (for example faithfulness to the context, entity precision, etc.), and then to be able to zoom into the performance more. For example in the case of faithfulness to the context, being able to see the claims which were identified as contradicting the original document.

**B5.2 What information does an analyst need to judge whether a summary is reliable and to verify a flagged error independently (justification, source references, other source information besides the original document)? T4-Q4, T9-Q12**
**Antwoord Rabobank:** You can assume that the analysts would also be using the source references from which the summary is created as a way to judge reliability.

**B5.3 How should the system communicate that a claim may be wrong, is insufficiently supported, or could not be verified, so the analyst can act? T4-Q5**
**Antwoord Rabobank:** Perhaps some labels of each contradicting or unverifiable claims to make it clearer. In the case of contradicting claims, it could be interesting to show the contradicting parts from the source documentation if possible.

**B5.4 Should a reliability score be shown to the end user? If so, as a percentage or otherwise, and how should it be presented? T2-Q3**
**Antwoord Rabobank:** An overall reliability score could be interesting, but most likely the underlying scores will be most informative so it would be good in that case to have both. For the presentation you are free to choose what would be most intuitive, the most important part is to keep in mind that analysts will not know how the scores are calculated behind the scenes, so it is important to have clear descriptions in the final report of the metrics. It’s best to avoid technical language and focus on the interpretation of the metrics for them (what does it actually say about the summary when a score is high vs when a score is low).

## B6. Evaluation framework and acceptance

**B6.1 When is an automatic evaluation framework reliable enough for this application? T9-Q13**
**Antwoord Rabobank:** There are a few ways you could check the reliability; consistency with human reviews, consistency with itself (does it always give the same score), and the behaviour of the scores when applied to purposefully corrupted summaries. Overall, it is likely not realistic to get a 100% reliability especially because humans also do not agree with each other. However, if the evaluation framework would give very different outputs each time or has a very low correlation with human scores, that would be a red flag. There is no fixed threshold for the reliability, so feel free to propose one and make a trade-off with the alternative (which would be human evaluation)

**B6.2 How much may scores vary when the same summary is evaluated several times? T9-Q17**
**Antwoord Rabobank:** There is no specific tolerance for score variation. It could be interesting to set some hypothetical threshold for passing and failing, and then checking how often a repeat evaluation changes the result from ‘pass’ to ‘fail’ or vice versa. Alternatively, one could look at the standard deviation of metric means over multiple runs. If std $\leq$ 0.05 (on 0–1 scale), variability could be considered low and if it would be \textgreater{}0.15 then it would be high. Note that if the variability is high, more evaluation passes may be needed to get a reliable per-sample average.

**B6.3 What processing time per summary is acceptable? T9-Q18**
**Antwoord Rabobank:** For now, it’s okay not to put a limit on processing time, as we can also run this as a batch process instead of running it in real-time. It could be interesting however if you are considering multiple approaches to report the processing time at the end and make a trade- off between them

**B6.4 What conditions must the tool meet before it could actually be used (functionality, reliability, speed, usability, privacy, transparency, verifiability)? T4-Q10**
**Antwoord Rabobank:** It would be most important to show that the tool catches important errors and omissions on unseen examples, explains its flags with source references, and produces stable results. Make it clear what was checked and what could not be verified. If we were to bring it to production then the relevant Rabobank privacy, security, governance and operational requirements will of course be considered as well, but for now it is okay to leave that out of consideration.

**B6.5 How could a joint evaluation framework for business analysts and AI engineers be set up so both perspectives on quality are aligned? T2-Q4**
**Antwoord Rabobank:** In general it is always best to agree on one rubric and use it for both human reviews and automated tests. Analysts could define what counts as a material error or omission and label

 examples with reasons. AI engineers can turn those criteria into measurable checks and report agreement, missed serious errors, unnecessary flags and repeatability. Often we would first start with an initial version, then review disagreements together, refine the rubric, then test on a separate set.

**B6.6 Which (possibly conflicting) interests are at stake within Rabobank (accuracy, time savings, verifiability, accountability, confidentiality), and for which roles or departments? T4-Q8**
**Antwoord Rabobank:** In most cases like with the credit-report, the analysts will benefit from faster review, while it is still very important that the summaries are accurate. AI engineers who are creating the summarisation system need repeatable measures to compare versions without requiring manual review of every output. The main trade-offs are speed versus verification, and access to supporting evidence versus confidentiality.

## B7. Data and language

**B7.1 How were the five good and five bad example summaries assessed and selected? T9-Q14**
**Antwoord Rabobank:** The provided examples were based on five annual reports that are long and contain many different topics which is also realistic for the use-cases within the bank. We took the summary prompt for credit reports for business descriptions and adjusted it somewhat to be similar to our credit report use-case, although now the summarisation method was a little bit more simple. The five ‘bad’ example were done by implementing different kinds of corruptions to the summaries. You can check the ReadMe.md file in the provided files for more information.

**B7.2 Can additional financial documents, summaries and human reference assessments be made available? T9-Q15**
**Antwoord Rabobank:** Unfortunately we cannot share any human references, as our real summaries are based on confidential data. To expand the test set, you can use public annual and sustainability reports, create and verify summaries against those reports, or supplement them with a public dataset such as Newsroom, which includes human-written reference summaries.

**B7.3 Should the system support English only, or Dutch as well? If both, which has priority? T8-Q7, T9-Q20**
**Antwoord Rabobank:** In reality it supports both English and Dutch documents. Dutch is used more in the current use cases, but it is also completely fine to focus on English if that is more practical for your group.

## B8. Technical and governance constraints

**B8.1 Which language models does Rabobank use internally, and what technical and privacy limitations should guide our model choice? T8-Q1**
**Antwoord Rabobank:** At the moment, we mainly use OpenAI models with deployments specific to Rabobank, to ensure the data is not processed externally. However we are also exploring with Claude models and local smaller language models at the moment. The most important aspect is that sensitive data is not sent to external parties, so anything that is local or can be in a separate deployment is acceptable.

**B8.2 Which internal guidelines apply to developing and using AI systems? T9-Q19**
**Antwoord Rabobank:** The most important guidelines are what is referred within Rabobank as the ‘AI way of working’ which consists of multiple phases; Intake, Exploration, Develop&Test and Usage. The Intake phase is the starting point of the AI development journey. The goal is to define business needs, explain why those needs are worth solving, and assess whether the AI is prohibited or appropriate to address and solve the problem. At the intake phase, each project gets a model tiering assessment using the following dimensions: i. Materiality ii. Impact of Model Failure iii. Likelihood of Model Failure Next to that, each model also goes through a Risk classification based on the AI risks as defined in the EU AI Act:
 \textbullet{} Unacceptable Risk
 \textbullet{} High-Risk
 \textbullet{} Limited Risk
 \textbullet{} Minimal Risk The goal of the Exploration phase is to assess whether the identified business needs can and may be solved with AI to create value towards Rabobank’s objectives. This phase serves as an early validation step. The goal of the Develop & Test phase is to formally start building and testing your intended AI solution. The goal of the Develop & Test Phase is to create a production-ready AI system and deploy it in a compliant way. This phase involves formally building and testing your intended AI system as well as setting up all processes for continuous monitoring and improvements. The goal of the Usage phase is to let the end user use the insights of the solution in their (daily) process. An AI solution should have monitoring processes in place to keep track on usage, performance, and added value. And on the other hand monitoring will help to detect errors and to stay within law and regulations.

---
[Ontwerp- en ethiekreview](https://github.com/wanderwerkhoven-afk/multiview-pose-estimation/blob/main/projects/SummeryCheck/OntwerpEthiekReview_B2_Group4.tex) · [Terug naar wikidossier](README.md)
