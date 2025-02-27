Deze pagina beschrijft de belangrijkste onderdelen waaruit het Algoritmekader is opgebouwd. Elk van deze onderdelen vervult een specifieke functie binnen het Algoritmekader en draagt daardoor bij aan een verantwoorde ontwikkeling en inzet van algoritmes binnen de Nederlandse overheid. Samen vormen ze een samenhangend geheel dat overheidsinstanties helpt bij het implementeren en inkopen van algoritmes die voldoen aan wettelijke, ethische en maatschappelijke standaarden.

<!-- onderstaande alinea pas toevoegen als redactiestatuut definitief is, en duidelijk is waar die te vinden is, of als we ernaar kunnen linken! -->

<!-- -->

<!-- Voor verschillende onderdelen van het Algoritmekader, zoals _vereisten_, _maatregelen_ en _hulpmiddelen_, zijn ook formats beschikbaar die beschrijven hoe een dergelijke pagina eruit ziet (voor een bezoeker). Deze _formats_ staan in de _stijlgids_, een bijlage van het _'Redactiestatuut Algoritmekader'_. -->


# Vereisten
_Vereisten_ vormen de fundamentele eisen waaraan algoritmes binnen de Nederlandse overheid moeten voldoen. Ze vertegenwoordigen de minimale standaarden voor verantwoorde algoritmische toepassingen en zijn direct afgeleid uit wetten, regelgeving en beleidskaders. Vereisten zijn niet-onderhandelbaar en moeten worden nageleefd door alle overheidsinstanties die algoritmes ontwikkelen of implementeren. De vereisten bieden een duidelijk referentiepunt om te bepalen of een algoritme voldoet aan de gestelde normen.

Aan wélke vereisten een organisatie moet voldoen, is afhankelijk van je situatie. Als je een hoog-risico AI-systeem hebt volgens de AI Verordening, zul je aan meer vereisten moeten voldoen dan wanneer je een simpel algoritme hebt dat geen AI Systeem is. En als je persoonsgegevens verwerkt in een algoritme, zal moeten worden voldaan aan de AVG. 

De vereisten vind je in de GitHub `repository` in de map <a href="https://github.com/MinBZK/Algoritmekader/tree/main/docs/voldoen-aan-wetten-en-regels/vereisten/" target="_blank">docs/voldoen-aan-wetten-en-regels/vereisten/</a>. Meer informatie over de bestandsindeling [lees je hier](Over-het-Algoritmekader#bestandsindeling).


## Onderdelen van een Vereiste (voor de bezoeker)
In het format voor een Vereiste (onderdeel van de bijlage Stijlgids bij het Redactiestatuut, in wording), zie je de onderdelen die een Vereiste heeft wanneer een gebruiker van het Algoritmekader de vereiste bekijkt.

- Naam vereiste (De titel van de pagina)
- Filters (Aan welke fases, rollen en onderwerpen is een vereiste gelinkt?)
- Vereiste (De vereiste zelf: wat moet een organisatie doen?)
- Toelichting (Meer uitleg over de wet of regel waar de vereiste over gaat)
- Bronnen (Welke bronnen zijn gebruikt? Bij een vereiste zijn dit in elk geval links naar de relevante wet- of regelgeving)
- Van toepassing op (Op welke combinatie van labels uit de AI-Verordening is deze vereiste van toepassing?)
- Risico (Wat is het risico als deze vereiste niet wordt gevolgd?)
- Maatregelen (Welke maatregelen horen bij deze vereiste?)

<a href="https://minbzk.github.io/Algoritmekader/voldoen-aan-wetten-en-regels/vereisten" target="_blank">Bekijk de vereisten in het Algoritmekader</a> en kies een vereiste om die eens te bestuderen als voorbeeld. Dit is wat een gebruiker ook ziet. Hieronder wordt verder ingegaan op de onderdelen van een vereiste als je die als editor toevoegt of aanpast. Uitleg over de stappen die nodig zijn óm iets toe te voegen of aan te passen, [vindt je hier](https://github.com/MinBZK/Algoritmekader/wiki/Aanpassen-van-het-Algoritmekader).

## Onderdelen van een Vereiste (voor degene die toevoegt of aanpast)
Wanneer je een nieuwe vereiste toevoegt of een vereiste aanpast, komen bovenstaande onderdelen terug in de broncode van een vereiste, maar niet exáct in dezelfde volgorde.
Alle _metadata_ van een vereiste, die ervoor zorgt dat de vereiste aan de juiste rol, fase, onderwerp en labels uit de AI-Verordening wordt gekoppeld, staat bijvoorbeeld bovenaan de broncode van een vereiste.

De vereiste is altijd een _Markdown_-bestand, dus eindigend in de bestandsuitgang `.md`.  Markdown is de manier van styling. Dit is goed leesbare code, waarbij tekst wordt opgemaakt met heel korte stukjes code zoals `**Bold tekst**` of `# Titel` en `## Subtitel`, zodat het geheel leesbaar blijft. [Lees hier meer over opmaak in Markdown code.](https://www.markdownguide.org/basic-syntax/)

Hieronder zie je de broncode van een vereiste, per onderdeel toegelicht. Daarin staat uitgelegd waar aanpassingen gedaan moeten of kunnen worden wanneer een vereiste wordt toegevoegd of aangepast. Een **template** van een volledige vereiste in Markdown-format, kun je [hier vinden](https://github.com/MinBZK/Algoritmekader/tree/main/docs/templates/template-vereiste.md). Je kunt dit template als uitgangspunt gebruiken bij het maken van een nieuwe vereiste. 

Je kunt bovendien in de GitHub `repository` in de map <a href="https://github.com/MinBZK/Algoritmekader/tree/main/docs/voldoen-aan-wetten-en-regels/vereisten/" target="_blank">docs/voldoen-aan-wetten-en-regels/vereisten/</a> altijd even kijken in de broncode van bestaande vereisten en dat vergelijken met wat je op de website van het Algoritmekader ziet, om te snappen wat er precies gebeurt bij de vertaling van broncode naar website!

> [!WARNING]
> Let op: alle onderstaande metadata wordt ook gebruikt in andere applicaties, zoals de [beslishulp AI-Verordening](https://ai-verordening-beslishulp.apps.digilab.network/) en de [Algoritme Management Toolkit (AMT)](https://minbzk.github.io/ai-validation/projects/amt/).
> Dit betekent dat alle metadata correct moet worden ingevuld, omdat anders applicaties die het Algoritmekader als input gebruiken er afhankelijk van zijn.

### Bestandstitel van een vereiste
Gebruik voor de titel van het vereiste-bestand allereerst het `id` (lees hieronder meer daarover), en vul dat aan met één of enkele keywords die de vereiste omschrijven. Let op dat het vereiste-bestand eindigt in de bestandsuitgang `.md`.
Bijvoorbeeld: `aia-03-risicobeheersysteem.md`.

### Titel
Dit is de titel van de vereiste-pagina, en staat ook helemaal bovenaan op de pagina van een vereiste. Deze moet dus bondig zijn, en helder uitdrukken wat precies de regel of verplichting is:
~~~
---
title: Hier staat de titel, die in 1 zin de regel/wet/verplichting/gewenste situatie beschrijft.
~~~

### id
Op de regel eronder volgt het `id` van een vereiste. Dit is een uniek nummer, waarmee de vereiste gevonden kan worden, en naar verwezen kan worden. Let dus altijd goed op dat dit nummer uniek blijft. In dit `id` komt ook de wet terug die de bron vormde voor de vereiste, zoals `aia` voor AI-verordening, `avg` voor de AVG, etc. Tot slot wordt met het unieke nummer de volgorde van vereisten bepaald. Bínnen alle vereisten afkomstig uit bijvoorbeeld de AVG, geven we met het cijfer aan het einde van het `id` aan de hoeveelste vereiste dit is, bínnen het gehele lijstje.

Van het `id` is het belangrijk om voor een vereiste dus te checken:

- begint het met `urn:nl:ak:ver`? (`ver` staat voor "vereiste")
- klopt de code die de wet aanduidt? Bij twijfel, controleer de huidige vereisten op bestaande wetgeving. Voeg je een vereiste uit een nieuwe wet toe, die nog niet voorkam in het Algoritmekader, maak dan een nieuwe 3-letterige (unieke) code aan voor die wet.
- klopt het eindcijfer (dat bestaat uit 2 cijfers)? Bekijk de hele lijst met vereisten op de Algoritmekader website, of controleer de map met vereiste-bestanden om te checken of de volgorde nog klopt.
- klopt het `id` met de bestandsnaam? Dus begint de bestandsnaam met hetzelfde `id`?

~~~
id: urn:nl:ak:ver:aia-03
~~~

### Toelichting

~~~
toelichting: Hier staat in enkele zinnen uitgelegd wat de regel inhoudt. Maximaal 40 woorden.
~~~

### Vereiste koppelen aan levenscyclus
Nu volgt een (korte) lijst van de fases uit de levenscyclus waar deze vereiste bij hoort. Dat doe je op de volgende manier, waarbij hier álle fases zijn gegeven. In een vereiste moet dat er minimaal 1 zijn, en liefst maximaal 3. Lees verderop bij Levenscyclus meer over de levenscyclus.

~~~
levenscyclus:
- organisatieverantwoordelijkheden
- probleemanalyse
- ontwerp
- dataverkenning-en-datapreparatie
- ontwikkelen
- verificatie-en-validatie
- implementatie
- monitoring-en-beheer
- uitfaseren
~~~

In een vereiste zou dit er dus uit kunnen zien als:
~~~
levenscyclus:
- ontwerp
- implementatie
~~~

### Vereiste koppelen aan onderwerpen
Op dezelfde manier als het koppelen aan fases uit de levenscyclus, koppel je een vereiste aan één of meerdere onderwerpen:

~~~
onderwerp:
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

In een vereiste ziet dat er bijvoorbeeld uit als:
~~~
onderwerp:
- governance
- transparantie
~~~

### Vereiste koppelen aan rollen
En hetzelfde geldt voor de rollen:

~~~
rollen:
- projectleider
- jurist
- ontwikkelaar
- beleid-en-advies
~~~

In een uiteindelijke vereiste:
~~~
rollen:
- projectleider
~~~


### Vereisten koppelen aan de labels van de beslishulp

Om vereisten te kunnen filteren op basis van de [beslishulp AI-verordening](https://ai-verordening-beslishulp.apps.digilab.network/), zijn vereisten gekoppeld aan de labels die horen bij de beslishulp. 
Onderstaand een overzicht van alle mogelijke labels:

`soort-toepassing`:
- `ai-systeem`
- `ai-systeem-voor-algemene-doeleinden`
- `ai-model-voor-algemene-doeleinden`

`risicogroep`:
- `hoog-risico-ai-systeem`
- `geen-hoog-risico-ai-systeem`
- `uitzondering-van-toepassing`
- `verboden-ai-systeem`

`rol-ai-act`:
- `aanbieder`
- `gebruiksverantwoordelijke`
- `importeur`
- `distributeur`

`systeemrisico`:
- `systeemrisico`
- `geen-systeemrisico`
- `niet-van-toepassing`

`transparantieverplichting`:
- `transparantieverplichting`
- `geen-transparantieverplichting`
- `niet-van-toepassing`

`open-source`: 
- `open-source`
- `geen-open-source`
- `niet-van-toepassing`

Bij iedere vereiste moeten de voor die vereiste relevante labels worden toegevoegd aan de metadata. Bijvoorbeeld, het label: `risicogroep`: `hoog-risico-ai-systeem` wordt alleen toegevoegd aan een vereiste wanneer dit een vereiste is die geldt voor hoog-risico-AI-systemen. 

Hierdoor is het mogelijk om op de pagina van [vereisten](https://minbzk.github.io/Algoritmekader/voldoen-aan-wetten-en-regels/vereisten/) te filteren op basis van de beslishulp. Dat gebeurt op basis van combinatie van deze verschillende labels.

Voorbeeld:

~~~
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
~~~

### Niet weghalen
De volgende stukjes code blijven in elke vereiste staan, en hoef je niet aan te passen:
~~~
<!-- het volgende kun je laten staan, dit is nodig voor de styling van de website -->
hide:
- navigation
---

<!-- Onderstaande comment met "tags" laten staan, dit is nodig voor het functioneren van de website -->
<!-- tags -->
~~~

### De vereiste zelf
~~~
## Vereiste
Hier staat nog een keer duidelijk de verplichting/regel/gewenste situatie waar een organisatie zich aan móet houden. Dit kan vaak hetzelfde zijn als de title of toelichting die je hierboven in de metadata hebt meegegeven.
~~~

### Toelichting van een vereiste
Hier staat in enkele alinea's meer uitgelegd over de vereiste. Wat moet de gebruiker wel/niet doen? Wanneer? En volgens welke wet? Hoe moet die regel geïnterpreteerd worden?

Dit stuk vormt vaak de bulk van een vereiste pagina, zowel in de broncode, als uiteindelijk voor de gebruiker/lezer.
~~~
## Toelichting
Hier staat in enkele alinea's meer uitgelegd over de vereiste.

Wat moet de gebruiker wel/niet doen? Wanneer? En volgens welke wet?

Hoe moet die regel geïnterpreteerd worden?
~~~

### Bronnen van een vereiste
Hier staan, als lijstje, de bronnen van de vereiste. Liefst worden hier de exacte artikelen genoemd uit de betreffende wet, inclusief een link naar de wet.

~~~
## Bronnen

- (denk aan de extra enter vóór en na een lijstje met koppeltekens).
- [Artikel 12345, Voorbeeldwet](www.url van wetsartikel.nl)

~~~

### Niet weghalen
Onderstaande titel `Van toepassing op`, en de code met `tags-ai-act` laten staan, dit is nodig voor het functioneren van de website. Hier komen de goede labels te staan, afhankelijk van wat er in de metadata is aangegeven bij de verschillende AI-Verordening labels / profielen (zie hierboven).

~~~
## Van toepassing op 
<!-- tags-ai-act -->
~~~

### Risico van een vereiste

~~~
## Risico
Hier staat uitgelegd, in één alinea, wat het risico is als deze vereiste níet wordt geïmplementeerd.
~~~

### De maatregelen die horen bij een vereiste
Onderstaande tag met `list_maatregelen` is nodig voor het juist laten zien van een lijstje met de bijbehorende maatregelen bij deze vereiste. In maatregelbestanden wordt aangegeven bij welke vereisten die maatregel hoort.

LET OP: pas wel de code van de vereiste aan, zodat de góede maatregelen worden gebruikt. Waar hieronder dus nog `aia-02-documentatie-beoordeling-niet-hoog-risico-ai` staat, maak daarvan de bestandsnaam van de vereiste die je nu aan het aanpassen/toevoegen bent (exclusief de bestandsuitgang .md).

~~~
## Maatregelen { data-search-exclude }

<!-- list_maatregelen vereiste/aia-02-documentatie-beoordeling-niet-hoog-risico-ai no-search no-onderwerp no-rol no-levenscyclus -->
~~~


# Maatregelen
_Maatregelen_ zijn concrete adviezen, met acties en procedures die overheidsinstanties kunnen implementeren om aan de vereisten van het Algoritmekader te voldoen. Ze bieden praktische handvatten voor het waarborgen van bijvoorbeeld transparantie, menselijke controle, duurzaamheid en andere belangrijke aspecten van verantwoorde algoritmes.

Maatregelen kunnen technisch, procedureel of organisatorisch van aard zijn en variëren in complexiteit en toepasbaarheid afhankelijk van het type algoritme en de organisatie of -gebruikscontext. Ze zijn ontworpen om flexibel te zijn, en aangepast te kunnen worden aan de specifieke behoeften en risico's van verschillende algoritmische toepassingen en verschillende organisaties.

Hieronder lees je de broncode van een maatregel. Daarin staat uitgelegd waar aanpassingen gedaan moeten of kunnen worden wanneer een maatregel wordt toegevoegd of aangepast. De maatregel is altijd een _Markdown_-bestand, dus eindigend in de bestandsuitgang _.md_. Een template van een maatregel in Markdown-format, kun je hier [hier vinden](https://github.com/MinBZK/Algoritmekader/tree/main/docs/templates/template-maatregel.md). Je kunt dit  template als uitgangspunt gebruiken bij het maken van een nieuwe maatregel.

## Onderdelen van een maatregel (voor de bezoeker)

Een maatregel heeft de volgende onderdelen op de website:

- Titel maatregel (De titel van de pagina)
- Tags (Aan welke fases, rollen en onderwerpen is een maatregel gelinkt?)
- Maatregel (De maatregel zelf: wat is het advies voor overheidsorganisaties?)
- Toelichting (Meer uitleg over de maatregel)
- Risico (Wat is het risico als deze maatregel niet wordt toegepast?)
- Bijbehorende vereiste(n) (Wat is de bijbehorende vereiste?)
- Bronnen (Welke bronnen zijn gebruikt? Bij een vereiste zijn dit in elk geval links naar de relevante wet- of regelgeving)
- Voorbeelden (zijn er voorbeelden van organisaties die deze maatregel hebben toegepast?)

## Onderdelen van een maatregel (voor degene die toevoegt of aanpast)
Over het algemeen werken maatregelen op dezelfde manier als vereisten. Lees daarom eerst meer over [vereisten](https://github.com/MinBZK/Algoritmekader/wiki/Onderdelen-van-het-Algoritmekader#onderdelen-van-een-vereiste-voor-degene-die-toevoegt-of-aanpast). 

Maatregelen bevatten onderstaande onderdelen.

### Titel

Dit is de titel van de maatregel-pagina, en staat ook helemaal bovenaan op de pagina van een maatregel. Deze moet dus bondig zijn, en helder uitdrukken wat precies de regel of verplichting is:

~~~
title: Hier staat de titel, die in 1 zin de maatregel beschrijft.
~~~

### id

Op de regel eronder volgt het id van een maatregel. Dit is een uniek nummer, waarmee de maatregel gevonden kan worden, en naar verwezen kan worden. Let dus altijd goed op dat dit nummer uniek blijft. 
- Een id voor een maatregel heeft altijd de volgende structuur: `urn:nl:ak:mtr:xxx-yy`
- de `xxx` geeft de belangrijkste fase van de levenscyclus voor deze maatregel aan. Over het algemeen geldt: wanneer moet je deze maatregel echt uitvoeren? Dit bepaalt mede de volgorde van de maatregel
- de `yy` geeft het nummer van de maatregel aan. Dit bepaalt de volgorde van de maatregel. 
- het id van een maatregel moet overeen komen met de bestandsnaam

~~~
id: urn:nl:ak:mtr:owp-03
~~~

### Toelichting
Hier staat in enkele zinnen uitgelegd wat de regel inhoudt. Maximaal 40 woorden.

### Maatregel koppelen aan een vereiste 
Maatregelen dragen bij om te voldoen aan vereisten. Daarom kunnen we maatregelen koppelen aan vereisten. Dat doe je in de metadata van een vereiste.

Bepaal aan welke vereiste je de maatregel wilt koppelen, en zoek de bestandsnaam van de betreffende vereiste. 
Geef die bestandsnaam (let op! zonder de extensie `.md`) mee in de metadata:

~~~
vereiste: 
- aia-00-verboden-AI-praktijken
- aia-02-documentatie-beoordeling-niet-hoog-risico-ai
- aia-03-risicobeheersysteem
- bzk-01-algoritmeregister
- avg-10-recht-op-niet-geautomatiseerde-besluitvorming
~~~

### Maatregel koppelen aan de levenscyclus

Dit werkt hetzelfde als bij vereisten. Zie [vereiste koppelen aan de levenscyclus](https://github.com/MinBZK/Algoritmekader/wiki/Onderdelen-van-het-Algoritmekader#vereiste-koppelen-aan-levenscyclus).

### Maatregel koppelen aan onderwerpen

Dit werkt hetzelfde als bij vereisten. Zie [vereiste koppelen aan onderwerpen](https://github.com/MinBZK/Algoritmekader/wiki/Onderdelen-van-het-Algoritmekader#vereiste-koppelen-aan-onderwerpen).

### Maatregel koppelen aan rollen

Dit werkt hetzelfde als bij vereisten. Zie [vereiste koppelen aan rollen](https://github.com/MinBZK/Algoritmekader/wiki/Onderdelen-van-het-Algoritmekader#vereiste-koppelen-aan-rollen).

### Bronnen
Bij maatregelen geven we bronnen mee in de metadata. Dit betreft alleen de bronnen uit:
- [Toetsingskader van de Algemene Rekenkamer](https://www.rekenkamer.nl/onderwerpen/algoritmes/documenten/publicaties/2024/05/15/het-toetsingskader-aan-de-slag)
- [Onderzoekskader van de Auditdienst Rijk](https://www.rijksoverheid.nl/documenten/rapporten/2023/07/11/onderzoekskader-algoritmes-adr-2023)

Op basis van de informatie over deze bronnen in de metatdata, wordt er automatisch een mapping gemaakt tussen deze twee toetsingskaders en het Algoritmekader. We verwijzen als volgt naar deze bronnen (voorbeeld):
```
sources:
  ADR: 
  - DM.7
  - DM.9
  - DM.19
  ARK: 2.18
```

Achter `ADR` staan de maatregelen uit het onderzoekskader van de ADR die gerelateerd zijn aan deze maatregel. Indien het meedere maatregelen betreft, kan je deze opgeven door een opsomming. 
Achter `ARK` staan de maatregelen uit het toetsingskader van de ARK die gerelateerd zijn aan deze maatregel. Indien het meedere maatregelen betreft, kan je deze opgeven door een opsomming. 

Het script [analysis-maatregelen.py](https://github.com/MinBZK/Algoritmekader/blob/main/script/analysis-maatregelen.py) maakt een mapping hiervan, wat resulteert in de csv [relatie-ak-tot-toetsingskaders](https://github.com/MinBZK/Algoritmekader/blob/main/relatie-ak-tot-toetsingskaders.csv). Dit wordt automatisch geupdate bij iedere merge met main (indien er een wijziging is). 

### Niet weghalen

De volgende stukjes code blijven in elke maatregel staan, en hoef je niet aan te passen:

```
<!-- het volgende kun je laten staan, dit is nodig voor de styling van de website -->
hide:
- navigation
```

<!-- Onderstaande comment met "tags" laten staan, dit is nodig voor het functioneren van de website -->
<!-- tags -->

### Bijbehorende vereiste(n)
Onderstaand stuk tekst moet je laten staan. Dit zorgt er voor dat er een lijst van vereisten wordt gegenereerd op basis van de [metadata uit deze maatregel](https://github.com/MinBZK/Algoritmekader/wiki/Onderdelen-van-het-Algoritmekader#maatregel-koppelen-aan-een-vereiste). 

```
<!-- Hier volgt een lijst met vereisten op basis van de in de metadata ingevulde vereiste -->

<!-- Let op! onderstaande regel met 'list_vereisten_on_maatregelen_page' niet weghalen! Deze maakt automatisch een lijst van bijbehorende verseisten op basis van de metadata  -->
??? expander "Bekijk alle vereisten"
    <!-- list_vereisten_on_maatregelen_page -->

```

Het deel van de tekst `??? expander "Bekijk alle vereisten"` zorgt dat dit een uitklapbaar veld is. 

### Voorbeelden

Gebruik voor voorbeelden de volgende opmaak:

```
!!! example "Titel"

    Hier beschrijf je het voorbeeld.

```

# Hulpmiddelen
_Hulpmiddelen_ zijn impact assessments, templates, toetsinsgskaders en andere resources die de implementatie van het Algoritmekader ondersteunen. Ze zijn ontwikkeld om de toepassing van vereisten en maatregelen te vergemakkelijken en bieden praktische ondersteuning bij het doorlopen van verschillende stappen in het verantwoord ontwikkelen en inzetten van algoritmes.

Hulpmiddelen kunnen variëren van eenvoudige documentatiesjablonen tot bestaande toetsingskaders en technische standaarden voor het ontwikkelen van algoritmes. Ze weerspiegelen de nieuwste inzichten en best practices die andere (overheids)organisaties al gebruiken.

Hieronder lees je de broncode van een hulpmiddel. Daarin staat uitgelegd waar aanpassingen gedaan moeten of kunnen worden wanneer een hulpmiddel wordt toegevoegd of aangepast. Het hulpmiddel is altijd een _Markdown_-bestand, dus eindigend in de bestandsuitgang _.md_. Een template van een hulpmiddel in Markdown-format, kun je [hier vinden](https://github.com/MinBZK/Algoritmekader/tree/main/docs/templates/template-hulpmiddel.md). Je kunt dit template als uitgangspunt gebruiken bij het maken van een nieuw hulpmiddel.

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

De levenscyclus bestaat uit de volgende fases. Dit zijn ook de codes die gebruikt kunnen worden wanneer je in de broncode van een vereiste, maatregel of hulpmiddel aangeeft aan welke _fases_ dat betreffende bestand gelinkt moet worden (zie voor uitleg hierover het kopje "Vereiste koppelen aan levenscyclus" hierboven).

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

## Woordenlijst 
De _woordenlijst_ biedt een verzameling definities van (technische) termen, concepten en jargon die in het Algoritmekader worden gebruikt. Het zorgt voor een gemeenschappelijk begrip en consistente interpretatie van terminologie door gebruikers van het Algoritmekader. De definities zijn zorgvuldig opgesteld om zowel technische nauwkeurigheid als toegankelijkheid voor niet-technische lezers te waarborgen.

Er zijn twee plekken waar definities worden opgeslagen:

- [in de docs map](https://github.com/MinBZK/Algoritmekader/blob/main/docs/overhetalgoritmekader/definities.md): dit is de woordenlijst die op de [website](https://minbzk.github.io/Algoritmekader/overhetalgoritmekader/definities/) te zien is. 
- [in de includes map](https://github.com/MinBZK/Algoritmekader/blob/main/includes/begrippenlijst.md): dit is de woordenlijst die wordt gebruikt voor de mouse-overs op de website. 

**Let op!** Mocht je dus een definitie willen toevoegen of aanpassen, dan moet je dit op 2 plekken aanpassen! 