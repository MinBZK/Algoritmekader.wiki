# Doel
Het Algoritmekader is een hulpmiddel voor overheden die algoritmes, waaronder AI (artificiële intelligentie), gebruiken. Hierin vind je de wetten en regels, hulpmiddelen en adviezen per situatie.

# Gebruikte tools/software
We maken gebruik van [Mkdocs](https://www.mkdocs.org/) en [Material for Mkdocs](https://squidfunk.github.io/mkdocs-material/) voor de website van het Algoritmekader. Met behulp van [Github Pages](https://pages.github.com/) wordt deze repository gedployd op https://minbzk.github.io/Algoritmekader/. Het Algoritmekader maakt gebruik van de betaalde versie van Material for Mkdocs: [insiders](https://squidfunk.github.io/mkdocs-material/insiders/). Hierdoor kunnen we van meer functionaliteiten gebruik maken, zoals het broodkruimelpad. 

## Updates van de gebruikte software
Iedere vrijdagochtend om 10.00 wordt er door [`dependabot`](https://github.com/MinBZK/Algoritmekader/blob/main/.github/dependabot.yml) gecheckt of er updates zijn van de gebruikte software. Hierdoor worden er automatisch `Pull requests` aangemaakt met eventuele updates. 

De gebruikte versienummers van de verschillende softwarepackages zijn te vinden in [het `requirements.txt` bestand](https://github.com/MinBZK/Algoritmekader/blob/main/requirements.txt).

> [!WARNING]  
> Let op dat de versie van Material for mkdocs in sync loopt met de versie van insiders. Controleer daarom bij updaten van de versie van material for mkdocs ook altijd de versie van [insiders op de MinBZK repo](https://github.com/MinBZK/mkdocs-material-insiders) en update deze eerst indien nodig. 

# Bestandsindeling
- In de [`docs`](https://github.com/MinBZK/Algoritmekader/tree/main/docs) map vind je alle bestanden die gepubliceerd worden op het Algoritmekader. Dit is de belangrijkste map waar alle inhoudelijke informatie te vinden is, zoals [vereisten](Onderdelen-van-het-Algoritmekader#vereisten), [maatregelen](Onderdelen-van-het-Algoritmekader#maatregelen) en [hulpmiddelen](Onderdelen-van-het-Algoritmekader#hulpmiddelen). 

![afbeelding](https://github.com/user-attachments/assets/b85ede4a-b9d4-4e95-8d9d-6c185c7c1bca)

- We maken gebruik van [markdown](https://www.markdownguide.org/) bestanden, te herkennen aan de extensie `.md`. Dit is een formaat voor platte tekstbestanden. Met behulp van [basis syntax](https://www.markdownguide.org/basic-syntax/) van markdown bestanden kan je eenvoudig de tekst opmaken: koppen toevoegen, tekst dikgedrukt maken, opsommingen maken, etc.  Daarnaast maken we gebruik van [material for mkdocs](https://squidfunk.github.io/mkdocs-material) waardoor er meer opties zijn voor vormgeving, zoals [aparte blokken voor opmerkingen](https://squidfunk.github.io/mkdocs-material/reference/admonitions/). 

# Iinstellingen van de website
In het bestand [`mkdocs.yml`](https://github.com/MinBZK/Algoritmekader/blob/main/mkdocs.yml) worden instellingen van de website gespecifeerd. Hier vind je bijvoorbeeld de instellingen over:
- de navigatie van de website (de tabs bovenin)
- de sitenaam en beschrijviing van de site
- de styling van de website
- de gebruikte extensies en andere afhankelijkheden. 

# Nieuwe versies / releases

Het Algoritmekader werkt met versienummers. In 2024 werd er ongeveer eens in de 6 weken een nieuwe versie van het AK gepubliceerd. Er is voor deze werkwijze gekozen omdat:
- Dit duidelijkheid geeft aan gebruikers: voor gebruikers is duidelijk wanneer de inhoud van het AK verandert. Eventueel kan je als gebruiker ook terug naar een oude versie
- Dit voor het team duidelijkheid brengt in wanneer je iets publiceert in het AK. Bij iedere release wordt er gekeken welk stuk inhoud 'af' genoeg is voor publicatie. Dit brengt structuur.  

Bij [releases](https://github.com/MinBZK/Algoritmekader/releases) kan je zien welke releases er zijn geweest, en kan je ook de broncode van iedere versie van het AK terugvinden. 

De nummering werkt als volgt:

- `v1.1`
- `v1.2`
- `v1.3`
- `...`
- `v1.6`
- `v1.6.1`
- `v2.0`
- `v.2.1`

Het is belangrijk dat er bij **inhoudelijke** wijzigingen een nieuwe versienummer wordt aangemaakt (bijvoorbeeld `v2.1` naar `v2.2`. In sommige gevallen is er een extra extensie aan toegevoegd (bijvoorbeeld `v1.6.1`).  Dat geeft aan dat er tussentijds toch een wijziging is geweest. Dit zijn nooit inhoudelijke wijzigingen, maar het oplossen van (technische) fouten of bugs. 

De versie die online staat op de [website](https://minbzk.github.io/Algoritmekader/) is altijd de versie die hoort bij het meest recente versienummer. 

> [!WARNING] 
> Voordat je een nieuwe release maakt, moet je zorgen dat de volgende dingen aangepast zijn:
> - Versienummer in de header aanpassen
> - Versienummer op de homepage aanpassen
> - Versienummer in de titel van de site aanpassen (in het bestand [mkdcos.yml](https://github.com/MinBZK/Algoritmekader/blob/main/mkdocs.yml)
> - Versienummer aanpassen op de pagina [over het algoritmekader](https://github.com/MinBZK/Algoritmekader/blob/main/docs/overhetalgoritmekader/over-het-algoritmekader.md)

## Hoe maak je een nieuwe release?
Pas wanneer je een nieuwe release aanmaakt, worden aanpassingen die in de `main` branch zijn gedaan zichtbaar op de [website](https://minbzk.github.io/Algoritmekader/). Dit gebeurt door dit [script](https://github.com/MinBZK/Algoritmekader/blob/main/.github/workflows/main.yaml). Onderstaand staat beschreven hoe je een nieuwe release aanmaakt:

1. Ga naar [Releases](https://github.com/MinBZK/Algoritmekader/releases) in de Github repository. 

![Screenshot 2025-02-26 at 10 42 06](https://github.com/user-attachments/assets/4dd63a64-5bb6-4903-bf6e-c69030a6ba0e)

2. Klik op de knop `Draft a new release`

3. Maak nu een nieuwe `tag` die het juiste versienummer aangeeft. 

4. Geef een passende titel aan de release. Dit is bijvoorbeeld `Algoritmekader v2.1`

5. Klik op `Generate release notes` om een automatisch een lijst te genereren van de aanpassingen die er zijn geweest sinds de laatste versie. 

6. Eventueel kan je de release nog als `draft` opslaan. 

7. Als je klaar bent voor de release, klik je op `Publish release`. Het kan nu even duren voordat de aanpassingen zichtbaar zijn op de [website](https://minbzk.github.io/Algoritmekader/). 

# Backlog / openstaande vragen en suggesties

Het AK moet de komende periode geactualiseerd worden. Openstaande vragen, suggesties en gevonden fouten worden verzameld bij [Issues](https://github.com/MinBZK/Algoritmekader/issues). Iedereen kan een issue aanmaken. Dit doen we vaak zelf, om overzicht te houden in ons werk, maar ook gebruikers kunnen hier vragen stellen of suggesties doen. 

Je kan deze lijst van taken dus zien als de backlog voor het Algoritmekader.  

Wanneer je een taak hebt afgehandeld, kan je het issue 'sluiten'.
Als je een issue koppelt aan een pull-request, wordt het issue automatisch gesloten wanneer een pull-request wordt gemergd. 

# Afhankelijkheden met andere producten

Het Algoritmekader kent afhankelijkheden met andere producten. Dat betekent dat veranderingen in het AK effect kunnen hebben op andere producten. Dat gaat om:

- de [beslishulp AI-verordening](https://ai-verordening-beslishulp.apps.digilab.network/)
- de [Algoritme Management Toolkit](https://amt.prd.apps.digilab.network/)

Hierdoor is het belangrijk door voldoende aandacht te besteden aan bijvoorbeeld de metadata van de vereisten en maatregelen. 