Deze pagina beschrijft de belangrijkste onderdelen waaruit het Algoritmekader is opgebouwd. Elk van deze onderdelen vervult een specifieke functie binnen het Algoritmekader en draagt daardoor bij aan een verantwoorde ontwikkeling en inzet van algoritmes binnen de Nederlandse overheid. Samen vormen ze een samenhangend geheel dat overheidsinstanties helpt bij het implementeren en inkopen van algoritmes die voldoen aan wettelijke, ethische en maatschappelijke standaarden.

<!-- onderstaande alinea pas toevoegen als redactiestatuut definitief is, en duidelijk is waar die te vinden is, of als we ernaar kunnen linken! -->

<!-- -->

<!-- Voor verschillende onderdelen van het Algoritmekader, zoals _vereisten_, _maatregelen_ en _hulpmiddelen_, zijn ook formats beschikbaar die beschrijven hoe een dergelijke pagina eruit ziet (voor een bezoeker). Deze _formats_ staan in de _stijlgids_, een bijlage van het _'Redactiestatuut Algoritmekader'_. -->


# Vereisten
_Vereisten_ vormen de fundamentele eisen waaraan algoritmes binnen de Nederlandse overheid moeten voldoen. Ze vertegenwoordigen de minimale standaarden voor verantwoorde algoritmische toepassingen en zijn direct afgeleid uit wetten, regelgeving en beleidskaders. Vereisten zijn niet-onderhandelbaar en moeten worden nageleefd door alle overheidsinstanties die algoritmes ontwikkelen of implementeren. De vereisten bieden een duidelijk referentiepunt om te bepalen of een algoritme voldoet aan de gestelde normen.

Aan wélke vereisten een organisatie moet voldoen, is afhankelijk van je situatie. Als je een hoog-risico AI-systeem hebt volgens de AI Verordening, zul je aan meer vereisten moeten voldoen dan wanneer je een simpel algoritme hebt dat geen AI Systeem is. En als je persoonsgegevens verwerkt in een algoritme, zal moeten worden voldaan aan de AVG. 

De vereisten vind je in de GitHub repository in de map <a href="https://github.com/MinBZK/Algoritmekader/tree/main/docs/voldoen-aan-wetten-en-regels/vereisten/" target="_blank">docs/voldoen-aan-wetten-en-regels/vereisten/</a>. Meer informatie over de bestandsindeling [lees je hier](Over-het-Algoritmekader#bestandsindeling).


## Onderdelen van een Vereiste (voor de bezoeker)
In het format voor een Vereiste (onderdeel van de bijlage Stijlgids bij het Redactiestatuut), zie je de onderdelen die een Vereiste heeft wanneer een gebruiker van het Algoritmekader de vereiste bekijkt. **(link volgt)**

- Naam vereiste (De titel van de pagina)
- Filters (Aan welke fases, rollen en onderwerpen is een vereiste gelinkt?)
- Vereiste (De vereiste zelf: wat moet een organisatie doen?)
- Toelichting (Meer uitleg over de wet of regel waar de vereiste over gaat)
- Bronnen (Welke bronnen zijn gebruikt? Bij een vereiste zijn dit in elk geval links naar de relevante wet- of regelgeving)
- Van toepassing op (Op welke combinatie van labels uit de AI-Verordening is deze vereiste van toepassing?)
- Risico (Wat is het risico als deze vereiste niet wordt gevolgd?)
- Maatregelen (Welke maatregelen horen bij deze vereiste?)

<a href="https://minbzk.github.io/Algoritmekader/voldoen-aan-wetten-en-regels/vereisten" target="_blank">Bekijk de vereisten in het Algoritmekader</a> en kies een vereiste om die eens te bestuderen als voorbeeld. Dit is wat een gebruiker ook ziet. Hieronder wordt verder ingegaan op de onderdelen van een vereiste als je die als editor toevoegt of aanpast. Uitleg over de stappen die nodig zijn óm iets toe te voegen of aan te passen, vindt je hier. **(link volgt)**

## Onderdelen van een Vereiste (voor degene die toevoegt of aanpast)
Wanneer je een vereiste nieuw toevoegt of een bestaande vereiste aanpast, komen bovenstaande onderdelen terug in de broncode van een vereiste, maar niet exáct in dezelfde volgorde.
Alle metadata van een vereiste, die ervoor zorgt dat de vereiste aan de juiste rol, fase, onderwerp en labels uit de AI-Verordening wordt gekoppeld, staat bijvoorbeeld bovenaan de broncode van een vereiste.

Hieronder lees je de broncode van een vereiste. Daarin staat uitgelegd waar aanpassingen gedaan moeten of kunnen worden wanneer een vereiste wordt toegevoegd of aangepast. De vereiste is altijd een _Markdown_-bestand, dus eindigend in de bestandsuitgang _.md_. Een template van een vereiste in Markdown-format, kun je hier **(link volgt)** vinden. Je kunt dit template als uitgangspunt gebruiken bij het maken van een nieuwe vereiste. 

~~~
---
title: Hier staat de titel, die in 1 zin de regel/wet/verplichting/gewenste situatie beschrijft.

id: urn:nl:ak:ver:aia-00 <!-- dit is een uniek nummer voor elke vereiste,
dat eindigt in een code die de wet beschrijft (aia voor AI-verordening, avg voor de AVG, etc.)
en een cijfer voor de volgorde van vereisten binnen alle vereisten in het Algoritmekader afkomstig uit die wet -->

toelichting: Hier staat in enkele zinnen uitgelegd wat de regel inhoudt. Maximaal 40 woorden.
Deze toelichting wordt momenteel niet gebruikt op de website (voorheen wel), en is optioneel.

<!-- nu volgt een (korte) lijst van de fases uit de levenscyclus waar deze vereiste bij hoort.
Dat moet er minimaal 1 zijn, en liefst maximaal 3. Lees verderop bij Levenscyclus uit welke fase-codes je kunt kiezen. -->
levenscyclus:
- ontwerp
- implementatie

<!-- idem voor onderwerpen: -->
onderwerp:
- governance
- transparantie

<!-- idem voor rollen: -->
rollen:
- projectleider

<!-- uitlegt volgt nog over deze labels: -->
soort-toepassing:
- ai-systeem
- ai-systeem-voor-algemene-doeleinden
risicogroep:
- geen-hoog-risico-ai-systeem
rol-ai-act:
- aanbieder
transparantieverplichting: 
- geen-transparantieverplichting
- transparantieverplichting 
systeemrisico:
- niet-van-toepassing
open-source: 
- open-source
- geen-open-source
- niet-van-toepassing
uitzondering: 
- risicogroep-uitzondering-van-toepassing
- ("soort-toepassing-ai-systeem-voor-algemene-doeleinden" || "soort-toepassing-ai-systeem") && "open-source-open-source" && "transparantieverplichting-geen-transparantieverplichting" && "risicogroep-geen-hoog-risico-ai-systeem"

<!-- het volgende kun je laten staan, dit is nodig voor de styling van de website -->
hide:
- navigation
---

<!-- Onderstaande comment met "tags" laten staan, dit is nodig voor het functioneren van de website -->
<!-- tags -->

## Vereiste
Hier staat nog een keer duidelijk de verplichting/regel/gewenste situatie waar een organisatie zich aan móet houden. Dit kan vaak hetzelfde zijn als de title of toelichting die je hierboven in de metadata hebt meegegeven.

## Toelichting
Hier staat in enkele alinea's meer uitgelegd over de vereiste. Wat moet de gebruiker wel/niet doen? Wanneer? En volgens welke wet? Hoe moet die regel geïnterpreteerd worden?

## Bronnen

- hier staan, als lijstje, de bronnen van deze vereiste (denk aan de extra enter vóór en na een lijstje met koppeltekens).
- liefst worden hier de exacte artikelen genoemd uit de betreffende wet, inclusief een link naar de wet op
- [Artikel 12345, Voorbeeldwet](hier staat de url)

## Van toepassing op 
<!-- Onderstaande comment met "tags-ai-act" laten staan, dit is nodig voor het functioneren van de website. Hier komen de goede labels te staan, afhankelijk van wat er in de metadata is aangegeven bij de verschillende AI-Verordening labels / profielen -->
<!-- tags-ai-act -->

## Risico
Hier staat uitgelegd, in één alinea, wat het risico is als deze vereiste níet wordt geïmplementeerd.

## Maatregelen { data-search-exclude }

<!-- Onderstaande tag met "list_maatregelen" is nodig voor het juist laten zien van een lijstje met de bijbehorende maatregelen bij deze vereiste. In maatregelbestanden wordt aangegeven bij welke vereisten die maatregel hoort.
LET OP: pas wel de code van de vereiste aan, zodat de góede maatregelen worden gebruikt. Waar hieronder dus nog "aia-02-documentatie-beoordeling-niet-hoog-risico-ai" staat, maak daarvan de bestandsnaam van de vereiste die je nu aan het aanpassen/toevoegen bent (exclusief de bestandsuitgang .md) -->

<!-- list_maatregelen vereiste/aia-02-documentatie-beoordeling-niet-hoog-risico-ai no-search no-onderwerp no-rol no-levenscyclus -->

~~~

Je kunt in de GitHub repository in de map <a href="https://github.com/MinBZK/Algoritmekader/tree/main/docs/voldoen-aan-wetten-en-regels/vereisten/" target="_blank">docs/voldoen-aan-wetten-en-regels/vereisten/</a> altijd even kijken in de broncode van bestaande vereisten en dat vergelijken met wat je op de website van het Algoritmekader ziet, om te snappen wat er precies gebeurt bij de vertaling van broncode naar website!


# Maatregelen
_Maatregelen_ zijn concrete adviezen, met acties en procedures die overheidsinstanties kunnen implementeren om aan de vereisten van het Algoritmekader te voldoen. Ze bieden praktische handvatten voor het waarborgen van bijvoorbeeld transparantie, menselijke controle, duurzaamheid en andere belangrijke aspecten van verantwoorde algoritmes.

Maatregelen kunnen technisch, procedureel of organisatorisch van aard zijn en variëren in complexiteit en toepasbaarheid afhankelijk van het type algoritme en de organisatie of -gebruikscontext. Ze zijn ontworpen om flexibel te zijn, en aangepast te kunnen worden aan de specifieke behoeften en risico's van verschillende algoritmische toepassingen en verschillende organisaties.

Hieronder lees je de broncode van een maatregel. Daarin staat uitgelegd waar aanpassingen gedaan moeten of kunnen worden wanneer een maatregel wordt toegevoegd of aangepast. De maatregel is altijd een _Markdown_-bestand, dus eindigend in de bestandsuitgang _.md_. Een template van een maatregel in Markdown-format, kun je hier **(link volgt)** vinden. Je kunt dit  template als uitgangspunt gebruiken bij het maken van een nieuwe maatregel.

~~~
broncode volgt
~~~


# Hulpmiddelen
_Hulpmiddelen_ zijn impact assessments, templates, toetsinsgskaders en andere resources die de implementatie van het Algoritmekader ondersteunen. Ze zijn ontwikkeld om de toepassing van vereisten en maatregelen te vergemakkelijken en bieden praktische ondersteuning bij het doorlopen van verschillende stappen in het verantwoord ontwikkelen en inzetten van algoritmes.

Hulpmiddelen kunnen variëren van eenvoudige documentatiesjablonen tot bestaande toetsingskaders en technische standaarden voor het ontwikkelen van algoritmes. Ze weerspiegelen de nieuwste inzichten en best practices die andere (overheids)organisaties al gebruiken.

Hieronder lees je de broncode van een hulpmiddel. Daarin staat uitgelegd waar aanpassingen gedaan moeten of kunnen worden wanneer een hulpmiddel wordt toegevoegd of aangepast. Het hulpmiddel is altijd een _Markdown_-bestand, dus eindigend in de bestandsuitgang _.md_. Een template van een hulpmiddel in Markdown-format, kun je hier **(link volgt)** vinden. Je kunt dit template als uitgangspunt gebruiken bij het maken van een nieuw hulpmiddel.

~~~
broncode volgt
~~~

# Voldoen aan wetten en regels
De **vereisten, maatregelen en hulpmiddelen** helpen gezamenlijk om te voldoen aan wetten en regels. De pagina _Voldoen aan wetten en regels_ omvat dan ook deze drie sets. Daarnaast bevat deze sectie specifieke uitleg over de AI-Verordening, bestaande uit:

- AI-Verordening in het kort
- Tijdlijn AI-Verordening
- Beslishulp AI-verordening


# Levenscyclus
De _levenscyclus_ verwijst naar de verschillende fases die een algoritmeproject doorloopt, van initiële probleemanalyse tot het (eventueel) uitfaseren (de levenscyclus begint met een fase 0: organisatieverantwoordelijkheden, wat adviezen omvat die gaan over de organisatie, voorafgaand aan een specifiek algoritmeproject). Voor elke fase zijn er specifieke vereisten en maatregelen gedefinieerd die relevant zijn voor de uitdagingen en risico's die in die specifieke fase kunnen optreden. De levenscyclus-benadering zorgt voor een continue aandacht voor verantwoordelijkheid gedurende een traject van algoritmeontwikkeling of -inkoop.

De vereisten, maatregelen en hulpmiddelen zijn steeds gekoppeld aan (één of meerdere) fases uit de levenscyclus. Daarmee vormt de levenscyclus een manier van kijken naar (en filteren van) deze drie sets.

De levenscyclus bestaat uit de volgende fases. Dit zijn ook de codes die gebruikt kunnen worden wanneer je in de broncode van een vereiste, maatregel of hulpmiddel aangeeft aan welke _fases_ dat betreffende bestand gelinkt moet worden.

~~~
0. organisatieverantwoordelijkheden
1. probleemanalyse
2. ontwerp
3. dataverkenning-en-datapreparatie
4. ontwikkelen
5. verificatie-en-validatie
6. implementatie
7. monitoring-en-beheer
8. uitfaseren
~~~

# Rollen
_Rollen_ definiëren de verantwoordelijkheden en taken van verschillende belanghebbenden betrokken bij het ontwikkelen, implementeren en beheren van algoritmes binnen overheidsorganisaties. Het Algoritmekader identificeert sleutelrollen zoals de ontwikkelaar, de jurist, beleid en advies en de projectleider.

De vereisten, maatregelen en hulpmiddelen worden gekoppeld aan (één of meerdere van) de verschillende rollen. Ook de rollen zijn hiermee dus een manier van kijken naar (en filteren van) die drie sets.

In het Algoritmekader bestaan de volgende 4 rollen. Dit zijn ook de codes die gebruikt kunnen worden wanneer je in de broncode van een vereiste, maatregel of hulpmiddel aangeeft aan welke _rollen_ dat betreffende bestand gelinkt moet worden.

~~~
- projectleider
- jurist
- ontwikkelaar
- beleid-en-advies
~~~

# Onderwerpen
_Onderwerpen_ vertegenwoordigen de belangrijkste aandachtsgebieden waarop het Algoritmekader zich richt, zoals transparantie, non-discriminatie, privacy en gegevensbescherming. Elk onderwerp omvat een reeks gerelateerde vereisten, maatregelen en hulpmiddelen die gerelateerd zijn aan dat specifieke aspect van verantwoorde algoritmes. De onderwerpen zijn afgeleid uit wettelijke frameworks, ethische principes en maatschappelijke verwachtingen ten aanzien van overheidstoepassingen van algoritmes. Ze bieden een structuur waarbinnen specifieke kwesties kunnen worden geadresseerd en beoordeeld.

De vereisten, maatregelen en hulpmiddelen worden gekoppeld aan (één of meerdere van) de verschillende onderwerpen. Ook de onderwerpen zijn hiermee dus een manier van kijken naar (en filteren van) die drie sets.

In het Algoritmekader komen de volgende onderwerpen voor. Dit zijn ook de codes die gebruikt kunnen worden wanneer je in de broncode van een vereiste, maatregel of hulpmiddel aangeeft aan welke _onderwerpen_ dat betreffende bestand gelinkt moet worden.

~~~
- bias-en-non-discriminatie
- data
- duurzaamheid
- governance
- fundamentele-rechten
- menselijke-controle
- privacy-en-gegevensbescherming
- publieke-inkoop
- technische-robuustheid-en-veiligheid
- transparantie
~~~

# Basiskennis algoritmes en AI

## Soorten algoritmes

## Risico van AI-systemen

## Impact van algoritmes

## Woordenlijst
De _woordenlijst_ biedt een verzameling definities van (technische) termen, concepten en jargon die in het Algoritmekader worden gebruikt. Het zorgt voor een gemeenschappelijk begrip en consistente interpretatie van terminologie door gebruikers van het Algoritmekader. De definities zijn zorgvuldig opgesteld om zowel technische nauwkeurigheid als toegankelijkheid voor niet-technische lezers te waarborgen.