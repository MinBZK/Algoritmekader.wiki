Op deze pagina vind je een instructie die je kan volgen als je aanpassingen wilt maken aan het Algoritmekader. 

> [!WARNING]  
> Deze instructie gaat ervanuit dat je schrijfrechten hebt op het Algoritmekader. Vraag deze rechten aan, indien je deze nodig denkt te hebben of maak gebruik van een [fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo). 

## Voordat je gaat beginnen met aanpassen
Voordat je gaat beginnen zijn er een paar dingen die handig zijn om te weten:

- We werken met het vier-ogen-principe. Dat betekent dat je nooit zomaar een aanpassing kan doen, maar er altijd een review van een collega nodig is. Een collega moet jouw wijziging altijd goedkeuren.
- Wijzigingen zijn niet gelijk zichtbaar op de [website](https://minbzk.github.io/Algoritmekader/). Deze worden pas zichtbaar nadat er een nieuwe [release](https://github.com/MinBZK/Algoritmekader/wiki/Over-het-Algoritmekader#nieuwe-versies--releases) is aangemaakt.  
- Github terminologie. Github maakt gebruik van een aantal termen, waarvan het handig is om te weten wat ze betekenen. 

| term | uitleg |
| --- | --- |
| issue | een taak die uitgevoerd kan worden. Dit kan bijvoorbeeld een vraag zijn of het project of een suggestie voor het project |
| commit | snapshot van het project op een bepaald moment | 
| branch | nieuwe / aparte versie van het project, een kopie waarin je wijzigingen kan aanbrengen | 
| pull-request | voorstel voor wijzigingen |
| merge | samenvoegen van verschillende wijzigingen uit verschillende branches |
| release | nieuwe versie van het project, met een versienummer |

Hoe deze begrippen met elkaar samenhangen blijkt uit onderstaand figuur:

<p align="center">
<img src="https://github.com/user-attachments/assets/e077c7b0-b922-4060-bf37-c8dc1a9266cd" width=75% height=50%>
</p>

## Stappenplan aanpassing doen in Github
### Stap 1: maak een Github account 
Maak een [Github account](https://github.com/) aan, of log in op Github.

### Stap 2: Ga naar de repository
Ga naar de [repository van het Algoritmekader](https://github.com/MinBZK/Algoritmekader).

### Stap 3: Aanmaken nieuwe branch
Maak een nieuwe `branch` aan. Dit is een kopie van het Algoritmekader, waarin je jouw aanpassingen kan doen. Geef de branch een logische naam. In dit voorbeeld is dat `release-v2.2/add-dots`.
De `main` branch is de hoofdversie van het Algoritmekader. In principe is dit de versie die online staat. 
Indien je al een branch hebt aangemaakt, dan navigeer je op dezelfde wijze naar jouw branch. 

<p align="center">
<img src="https://github.com/user-attachments/assets/ffbb2c2a-94e8-4a05-ae08-774c3ee2ef8d" width=50% height=50%>
</p>

### Stap 4: Navigeer naar het bestand dat je wilt aanpassen
Navigeer vervolgens naar het bestand dat je wilt aanpassen. Als je het bestand niet kan vinden, lees dan eerst meer over de [bestandsindeling](https://github.com/MinBZK/Algoritmekader/wiki/Over-het-Algoritmekader#bestandsindeling). 

<p align="center">
<img src="https://github.com/user-attachments/assets/9cd1f385-c0a1-4d80-b789-9bda37682fbc" width=75% height=75%>
</p>

> [!NOTE]  
> Wil je een nieuw bestand aanmaken i.p.v. een bestaand bestand aanpassen? Navigeer dan naar de juiste map en klik bovenin op `Add file` en vervolgens op `Create new file`. Kies nu de juiste bestandsnaam zodat dit past in de structuur. Let hier op de volgende aspecten:
> - bij maatregelen en vereisten bepaalt de bestandsnaam de volgorde van de maatregelen en de vereisten. Houd hier dus rekening mee.
> - bestandsnamen mogen geen spaties bevatten. Gebruik daarom `-` als koppelteken.
> - de extensie van het bestand moet zijn `.md`. Dat geeft aan het het een `markdown` bestand is (een type bestand voor platte tekstbestanden). 
> 
> <p align="center">
> <img src="https://github.com/user-attachments/assets/d05a81eb-f4d3-45c5-a91f-824772726b9c" width=75% height=75%>
> </p>

### Stap 5: Pas het bestand aan
Klik rechtsboven op het potloodicoontje: <img width="70" alt="afbeelding" src="https://github.com/user-attachments/assets/2b58f5c2-38ca-4289-8d09-e96e2f73ffd7" />
Je komt nu in de `edit-mode` van het betreffende bestand. Hier kan je een wijziging doen in de tekst. 

### Stap 6: 'Commit' je aanpassingen
Als je klaar bent met je wijziging klik je op `commit changes` rechtsbovenin. 

- Geef bij de `commit message` een duidelijke omschrijving mee van je aanpassing. 
- Indien je meer wijzigingen in 1x wilt doen, kan je dit op dezelfde manier doen in dezelfde branch. 

<p align="center">
<img src="https://github.com/user-attachments/assets/0b06a806-5f0c-4c85-babd-34e024735776" width=75% height=75%>
</p>

### Stap 7: Open een pull-request
Als je klaar bent met je wijzigingen is het tijd voor een review van een collega. Dit doe je door een [`pull-request`](https://github.com/MinBZK/Algoritmekader/pulls) aan te maken. Een `pull-request` is een voorstel om een set van wijzigingen uit een `branch` samen te voegen met een andere `branch`. In ons geval wil je altijd jouw wijzigingen uit je eigen branch (in het voorbeeld `release-v2.2/fix-typo`) samenvoegen met de `main` branch. Dan worden jouw wijzigingen ook doorgevoerd in de `main` branch. 

- Klik op `Code` linksboven om terug te gaan naar alle bestanden in jouw branch.
- Bovenin verschijnt nu een tekstblok waarin staat aangeveven wanneer de laatste wijzigingen in jouw branch zijn gemaakt. Klik hier op de knop `Compare & pull-request` om een `pull-request` aan te maken. 
- Geef jouw voorstel een titel en geef een duidelijke beschrijving van de aanpassingen die je hebt gedaan. 
- Klik op `Create pull-request` of `Create draft pull request`. Draft pull request betekent dat het nog in concept is. Dit geeft dus aan dat je nog bezig bent met jouw wijzigingen.

<p align="center">
<img src="https://github.com/user-attachments/assets/2bee3278-7dd1-47f2-970f-f58ec505e8ec" width=75% height=75%>
</p>

### Stap 8: Bekijk de wijzigingen die je hebt gedaan.
Nadat je een pull-request hebt aangemaakt, kan je zelf nog controleren of de wijzigingen die je hebt gedaan kloppen. Dit kan op twee manieren:
- **Tijdelijke preview:** Nadat je een pull-request hebt aangemaakt, wordt er automatisch een tijdelijke preview van de website met jouw wijzigingen erin aangemaakt. Dit is een tijdelijke link, die het mogelijk maakt dat je kan zien hoe jouw wijzigingen er straks uit zien op de website. Je kan deze link vinden in de pagina van de pull-request door onderstaand 'bericht' (herkenbaar door de raket 🚀). 
Bij elke aanpassing (of 'commit') die je doorvoert, wordt deze preview ververst. Let op: soms duurt het 1 of 2 minuten voordat de preview-link is gegenereerd of ververst. 

<p align="center">
<img src="https://github.com/user-attachments/assets/d7379cc8-6c56-4833-aad0-3d9d5f3fc6e9" width=50% height=75%>
</p>

- **Alleen de wijzigingen bekijken:** Een andere optie is om alleen de wijzigingen die je hebt gedaan te bekijken. Klik hiervoor op de tab `Files changed`. Hierin zie je alle bestanden die gewijzigd zijn in deze branch. 

<p align="center">
<img src="https://github.com/user-attachments/assets/c0899e18-d46e-48e3-a805-969f56126e9c" width=75% height=75%>
</p>

### Stap 9: Aanvullen informatie in pull-request
Als je zelf tevreden bent met je wijzigingen, vul je de informatie in de pull-request nog verder aan. Vul het volgende in:

- Geef aan bij welk [issue](https://github.com/MinBZK/Algoritmekader/issues) jouw wijzigingen horen. Lees meer in de [wiki over hoe we gebruik maken van issues](https://github.com/MinBZK/Algoritmekader/wiki/Over-het-Algoritmekader#backlog--openstaande-vragen-en-suggesties) in het Algoritmekader. Je kan hier het nummer invullen (als je die weet) of je kan zoeken. 
Door het koppelen van een issue aan een pull-request wordt de issue automatisch gesloten wanneer de pull-request wordt afgerond.

<p align="center">
<img src="https://github.com/user-attachments/assets/cfc7f6d4-f43e-4554-a4df-add9a1a40d0c" width=75% height=75%>
</p>

- Doorloop de checklist en vul de vinkjes in.

<p align="center">
<img src="https://github.com/user-attachments/assets/19e234a9-c6b6-4ace-a4a3-10b83adef611" width=75% height=75%>
</p>

- Indien je `pull-request` nog op draft staat, zet je deze nog op `Ready for review`. 

<p align="center">
<img src="https://github.com/user-attachments/assets/f6baa213-1910-4269-8e1c-503187f059bf" width=75% height=75%>
</p>

### Stap 10: Vraag een collega om te reviewen
Vraag nu een collega om jouw pull-request te reviewen. Eventueel kan je die collega 'assignen' aan het betreffende pull-request 

<p align="center">
<img src="https://github.com/user-attachments/assets/663390e9-1279-4101-ab0b-3cb5dfe90c4d" width=75% height=75%>
</p>

## Het reviewen van een pull-request
Een collega heeft gevraagd of je een pull-request wil reviewen. Wat nu?

### Stap 1: Open de pull-request
Open de betreffende [pull-request](https://github.com/MinBZK/Algoritmekader/pulls). 

### Stap 2: Bekijk de wijzigingen
Bekijk de wijzigingen die je collega heeft gemaakt. Er zijn twee manieren om de wijzigingen te bekijken:

- **Tijdelijke preview:** Nadat je een pull-request hebt aangemaakt, wordt er automatisch een tijdelijke preview van de website met jouw wijzigingen erin aangemaakt. Dit is een tijdelijke link, die het mogelijk maakt dat je kan zien hoe jouw wijzigingen er straks uit zien op de website. Je kan deze link vinden in de pagina van de pull-request door onderstaand 'bericht' (herkenbaar door de raket 🚀). 
Bij elke aanpassing (of 'commit') die je doorvoert, wordt deze preview ververst. Let op: soms duurt het 1 of 2 minuten voordat de preview-link is gegenereerd of ververst. 

<p align="center">
<img src="https://github.com/user-attachments/assets/d7379cc8-6c56-4833-aad0-3d9d5f3fc6e9" width=50% height=75%>
</p>

- **Alleen de wijzigingen bekijken:** Een andere optie is om alleen de wijzigingen die je hebt gedaan te bekijken. Klik hiervoor op de tab `Files changed`. Hierin zie je alle bestanden die gewijzigd zijn in deze branch. 

<p align="center">
<img src="https://github.com/user-attachments/assets/c0899e18-d46e-48e3-a805-969f56126e9c" width=75% height=75%>
</p>

### Stap 3: Plaats opmerkingen bij het voorstel voor wijzigingen
Als je opmerkingen of suggesties hebt op de tekst, kan je dit doorgeven via de pull-request. 

<p align="center">
<img src="https://github.com/user-attachments/assets/ec867e87-2fd2-429f-ac46-2e94b2fae98d" width=75% height=75%>
</p>

### Stap 4: Beoordeel de wijzigingen
Er zijn nu een paar opties:

- **comment**: algemene feedback, zonder dat je er een oordeel over geeft.
- **approve changes**: hiermee geef je aan dat je akkoord bent met de voorgestelde wijzigingen. 

<p align="center">
<img src="https://github.com/user-attachments/assets/74c2ead2-80ee-4312-840c-cfa9db1a377a" width=75% height=75%>
</p>
 
- **suggest changes**: hiermee geef je aan dat je vindt dat er nog wijzigingen plaats moeten vinden voordat je dit goedkeurt. 

<p align="center">
<img src="https://github.com/user-attachments/assets/94935602-f996-46ba-9c71-0d029c5e6ed4" width=75% height=75%>
</p>

Vervolgens moet degene die de pull-request heeft aangemaakt kijken naar jouw suggesties. Je kan suggesties gelijk 'comitten'. 
Uiteindelijk moet er een `approve` zijn van een andere collega voordat de wijzgingen kunnen worden doorgevoerd. 

<p align="center">
<img src="https://github.com/user-attachments/assets/7e58fe1d-79b4-4fa1-a056-d6c9abb237c5" width=75% height=75%>
</p>

### Stap 5: Merge de pull-request
Na een approve van een collega kan de wijziging worden gemergd met de `main` branch. 

<p align="center">
<img src="https://github.com/user-attachments/assets/71ac04e5-7192-46bb-9581-e65a957ad4b8" width=75% height=75%>
</p>

Verwijder na het mergen de desbetreffende branch. 

