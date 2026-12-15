# Duman Skills for business process analysis with AI

[English](#english) · [Nederlands](#nederlands)

## English

Staff retype orders from email and chase figures across spreadsheets. This free, open source Claude skill runs a business process analysis with AI on one task like that. It shows where the work gets stuck, what it costs a year, and what fixing it could save.

### How the business process analysis works

1. It interviews you about one real example, including how many come in a week, how long each takes and what an hour or a mistake costs.
2. AI agents research your software, competitors, public reviews, and sector rules.
3. A separate agent tries to knock down every idea, so weak ones drop out.
4. You get the review with three to five ranked ideas, their potential a year in hours, percent and money, a first step, and what stays with people.

### What you get back

The result is a concise operations review based on your figures and public information. In a test, the skill reviewed a made-up installation company that retypes paper job sheets into AFAS. These are its figures, and the gain is potential:

| Review item | Finding |
|---|---|
| Retyping and calling back now | About 1,700 hours and €65,000 a year |
| Potential gain | €42,000 to €52,000 a year in office time, if nearly all technicians use a digital job sheet |
| Waiting to be invoiced | About €130,000 of finished work at any time |

[Read the guide to business process analysis with AI](https://duman.cc/workflows/business-process-analysis-with-ai/).

### When to use it to improve operations

* Quotes that take days because prices sit in several spreadsheets.
* [Orders retyped from email into the ERP](https://duman.cc/workflows/order-email-to-erp/) causing delays and typos.
* A [month-end close that drags on](https://duman.cc/blog/bank-reconciliation-exception-workflows/) because bank lines do not match.
* Supplier [invoices that do not match](https://duman.cc/blog/ap-invoice-matching-exact-afas/) purchase orders.
* Routines only one person understands.
* Not knowing [where to start with AI](https://duman.cc/blog/where-to-start-with-ai-in-business/) in daily operations.

### Install

1. Download [ops-review.zip](https://github.com/Duman-Consulting/duman-skills/releases/latest/download/ops-review.zip).
2. In the Claude app (web or desktop), open 'Settings'.
3. Under 'Capabilities', switch on 'Code execution and file creation'. Check that web search is on in the chat.
4. Click 'Plugins'.
5. Click 'Add'.
6. Click 'Upload plugin' and select the ZIP.
7. Open a new chat and describe the problem.

In Claude Code:

```
/plugin marketplace add Duman-Consulting/duman-skills
/plugin install duman@duman-skills
```

Then run `/duman:ops-review`.

### Start: find the bottleneck in your process

Type a message describing a real problem:

* "We spend hours retyping order emails into our ERP every morning."
* "Our month-end reconciliation takes four days because bank lines do not match ledger entries."

### What happens with your data

Your input goes to Claude as in any Claude conversation; nothing goes to Duman Consulting. The skill reads only public web pages, fills in no forms and contacts nobody. Its agents are told to keep what you typed out of their searches.

### Questions

**Is the business process analysis free?**
Yes, the skill is free and open source under the MIT license. You need a Claude account, and a review uses more of your plan than a normal question.

**Do I need technical knowledge?**
No. You describe the work in plain words; the skill guides the review.

**Does it only recommend AI?**
No. Often the fix is not AI at all. It can be a setting in software you already use, a simpler template or a confirmation sent to the customer.

### About Duman Consulting

[Duman Consulting](https://duman.cc/) helps businesses turn their operations into AI workflows that run in their own cloud or on their own servers. We check whether AI fits the case, build it and maintain it. For help with an idea from your review, email hello@duman.cc.

## Nederlands

Medewerkers typen orders uit de mail over en zoeken cijfers bij elkaar in spreadsheets. Deze gratis, open source Claude-skill doet een procesanalyse met AI op zo'n taak. U ziet waar het werk vastloopt, wat het per jaar kost en wat een oplossing kan besparen.

### Zo werkt de procesanalyse met AI

1. De skill interviewt u over één praktijkvoorbeeld: hoeveel per week, hoe lang elk geval duurt en wat een uur of een fout kost.
2. AI-agents onderzoeken uw software, concurrenten, reviews en sectorregels.
3. Een aparte agent probeert elk idee onderuit te halen, zodat zwakke ideeën afvallen.
4. U krijgt de review met drie tot vijf ideeën op volgorde, het potentieel in uren, procenten en geld, een eerste stap en wat bij uw mensen blijft.

### Wat u terugkrijgt

De review gebruikt uw eigen cijfers en openbare gegevens. In een test beoordeelde de skill een fictief installatiebedrijf dat papieren werkbonnen overtypt in AFAS. Dit zijn de uitkomsten; de opbrengst is potentieel:

| Onderdeel | Uitkomst |
|---|---|
| Overtypen en nabellen nu | Circa 1.700 uur en € 65.000 per jaar |
| Mogelijke opbrengst | € 42.000 tot € 52.000 per jaar aan kantoortijd, als bijna alle monteurs met een digitale werkbon werken |
| Wachtend op facturatie | Op elk moment circa € 130.000 aan uitgevoerd werk |

[Lees de uitleg over procesanalyse met AI](https://duman.cc/nl/workflows/procesanalyse-met-ai/).

### Wanneer u bedrijfsprocessen wilt verbeteren

* Offertes die dagen kosten door losse spreadsheets.
* [Orders overtypen naar het ERP](https://duman.cc/nl/workflows/orderverwerking-automatiseren/) met vertraging en invoerfouten.
* Een [maandafsluiting die uitloopt](https://duman.cc/nl/blog/bankafstemming-automatiseren-uitzonderingen/) omdat bankregels niet aansluiten.
* Inkomende [facturen die afwijken van de inkooporder](https://duman.cc/nl/blog/facturen-automatisch-inboeken-exact-afas/).
* Werk dat maar één persoon begrijpt.
* Niet weten [waar u met AI moet beginnen](https://duman.cc/nl/blog/waar-beginnen-met-ai-in-je-bedrijf/) in het dagelijkse werk.

### Installatie

1. Download [ops-review.zip](https://github.com/Duman-Consulting/duman-skills/releases/latest/download/ops-review.zip).
2. Ga in de Claude-app (web of desktop) naar 'Settings'.
3. Schakel onder 'Capabilities' de optie 'Code execution and file creation' in. Controleer of web search in de chat aanstaat.
4. Klik op 'Plugins'.
5. Klik op 'Add'.
6. Klik op 'Upload plugin' en kies het ZIP-bestand.
7. Open een nieuwe chat en beschrijf het probleem.

In Claude Code:

```
/plugin marketplace add Duman-Consulting/duman-skills
/plugin install duman@duman-skills
```

Typ daarna `/duman:ops-review`.

### Starten: het knelpunt in uw proces vinden

Beschrijf een concreet knelpunt:

* "Wij zijn elke ochtend uren kwijt aan het overtypen van orders uit de mail naar Exact Online."
* "Onze maandafsluiting duurt vier dagen doordat bankafschriften niet aansluiten op het grootboek."

### Wat er met uw gegevens gebeurt

Alles wat u invoert gaat naar Claude, net als in elk Claude-gesprek; niets gaat naar Duman Consulting. De skill leest alleen openbare webpagina's, vult geen formulieren in en benadert niemand. De agents krijgen de opdracht om wat u typt buiten hun zoekopdrachten te houden.

### Vragen

**Is de procesanalyse gratis?**
Ja, de skill is gratis en open source onder de MIT-licentie. U heeft wel een Claude-account nodig, en een analyse verbruikt meer van uw bundel dan een gewone vraag.

**Heb ik technische kennis nodig?**
Nee. U beschrijft het werk in gewone woorden; de skill leidt de analyse.

**Beveelt de skill alleen AI aan?**
Nee. Vaak is AI niet het antwoord. Het kan een instelling zijn in software die u al gebruikt, een eenvoudiger sjabloon of een bevestiging aan de klant.

### Over Duman Consulting

[Duman Consulting](https://duman.cc/nl/) helpt bedrijven hun operatie om te zetten in AI-workflows die in hun eigen cloud of op eigen servers draaien. Wij kijken of AI bij de taak past, bouwen de workflow en onderhouden die. Wilt u hulp bij een idee uit uw review, mail dan naar hello@duman.cc.
