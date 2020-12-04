### Intro
We zitten allemaal veel binnen tijdens deze Corona pandemie. Maar bewegen we eigenlijk wel genoeg?  
De sportscholen zijn gesloten geweest, en het is nog maar de vraag of je daar nu wel wil komen.  
Maar ondertussen is het wel weer december geworden, de maand van het lekkere eten en vele drankjes.  
Hoe zit dat met jou? Hoeveel beweeg jij? en kom jij net als vele andere Nederlands ook kilo's aan?  
  
Uit [onderzoek van Hart van Nederland](https://www.hartvannederland.nl/nieuws/2020/helft-mensen-dikker-coronaquarantaine/) blijkt dat ongeveer de heflt van de mensen dikker is geworden.  
De voornaamste reden is meer snoepen, alcohol drinken en minder sporten.  
Er is echter ook een kleine groep dat juist is afgevallen tijdens de Corona crisis omdat ze juist meer zijn gaan sporten. 
  
We horen het veel in het nieuws, [Nederlanders zijn veel gaan wandelen](https://www.rtlnieuws.nl/economie/life/artikel/5193767/wandelen-populair-stijging-wandelaars-corona-wandelroutes) gedurende deze crisis, maar hoe zit dat nu eigenlijk?    
Ik en Justin zijn op onderzoek gegaan in het Amsterdamse Bos bij een kruising van meerdere hardlooproutes en wandelpaden. 
Hoeveel mensen wandelen er nu? Hoeveel zijn er aan het hardlopen? En houden we ons een beetje aan de corona maatregelen?

### Doel
Inzicht krijgen of we genoeg bewegen in de Corona crisis  
Wordt er nu meer gewandeld in de Corona crisis?  
Zijn er meer mensen begonnen met hardlopen door de Corona crisis?  

### Doelgroep
Mensen die meer willen bewegen en mensen die al veel in de natuur wandelen / hardlopen.

### Bronnen
[Hardloop routes Amsterdam](https://data.amsterdam.nl/datasets/IOWJ4z4vmfF8Hw/hardlooproutes/)  
[Amsterdamse Bos feiten en cijfers](https://www.amsterdamsebos.nl/organisatie/feiten-cijfers/)  
[Beweegrichtlijnen](https://www.sportenbewegenincijfers.nl/kernindicatoren/beweegrichtlijnen)  
[Hart van Nederland - De helft van de mensen worden dikker](https://www.hartvannederland.nl/nieuws/2020/helft-mensen-dikker-coronaquarantaine/)  
[RTL Nieuws - stijging wandelaars](https://www.rtlnieuws.nl/economie/life/artikel/5193767/wandelen-populair-stijging-wandelaars-corona-wandelroutes)


### Eigen data
* Hoeveel wandelaars
* Hoeveel hardlopers
* Hoeveel honden
* Hoeveel fietsers
* Groepsgrootte  
_Deze data wordt op strategische locatie in het Amsterdamse Bos verzameld_

### Hardloop routes Amsterdam in Qgis
![hardlooproutes-amsterdam3](https://user-images.githubusercontent.com/55492381/101150205-3c182200-3620-11eb-8756-431cabee23c7.png)


### Locatie
Het Amsterdamse Bos is volgens Strava een erg populaire locatie voor wandelaars, hardlopers en fietsers. In de dataset van hardlooproutes in Amsterdam hebben we een punt gevonden waar veel hardlooproutes in het Amsterdamse Bos kruizen. Dit is een mooie locatie om het aantal wandelaars en hardlopers te meten.

![Strava heatmap](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F376d4a03-6c65-4728-ad4f-f03892eae4e3%2Fkaart1.jpg?table=block&id=dbbc966c-bd26-47c6-b1f8-4ebd4a4e5091&width=1680&userId=4e74fb72-df84-4d65-bc49-463be6453161&cache=v2)

![Locatie](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F27388022-145f-4f98-9327-f226eec3e2f5%2Fkaart2.jpg?table=block&id=991028bd-ec70-4c07-8d4c-cf4f77acfdeb&width=1680&userId=4e74fb72-df84-4d65-bc49-463be6453161&cache=v2)

onze locatie in Qgis  
![Schermafbeelding 2020-12-04 om 11 05 22](https://user-images.githubusercontent.com/55492381/101150498-9dd88c00-3620-11eb-982d-bfcadbe43790.png)

## Onze data
| Wie  | 11.00 - 12.00 | 12.00 - 13.00  | Totaal |
| ------------- | ------------- | ------------- | ------------- |
| Wandelaar  | 104 | 110  | **214** |
| Hardloper  | 26| 35 | **61** |
| Wandelaar met hond | 25 | 30  | **55** |
| Groepje van 2  | 21 | 31  | **52** |
| Groepje van 3  | 3 | 6  | **9** |
| Groepje van 4  | 2 | 1  | **3** |
| Groepje van >5  | 4 | 4  | **8** |
| Hardloper begonnen tijdens Corona  | 11 | 12  | **23** |
| Hardloper pre Corona  | 15 | 19  | **34** |
| Hardloper ?? (geen antwoord)  | 0 | 4  | **4** |
| Fietser  | 15 | 27 | **42** |
| **Totaal**  | **226** | **279**  | **505** |
  
![data vis](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F50165269-b6b2-4988-8194-fd9831b6b749%2FScreenshot_2020-12-02_at_15.39.52.png?table=block&id=91fed789-8f9a-429a-b491-78d4ff2d108b&width=1190&userId=&cache=v2)

![data](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Fdb58aae0-d18c-4472-bc1e-6ccf9903b85f%2Fmeting.jpeg?table=block&id=6173c83d-08f1-42f0-b93e-d8ff4062df46&width=1540&userId=4e74fb72-df84-4d65-bc49-463be6453161&cache=v2)


## Concept
We willen in ons concept een verhaal vertellen. Allereerst willen we de lezers te pakken krijgen door te vragen of ze wel genoeg bewegen tijdens de Corona crisis. Vervolgens laten we de beweegrichtlijnen zien die we zo hebben vormgegeven dat ze makkelijk te lezen zijn. Hieruit kan je opmaken of je inderdaad echt genoeg beweegt. Aangezien veel mensen niet genoeg zullen bewegen hebben we een aantal mooie routes uitgelicht in het Amsterdamse Bos. En laten we de lezer zien dat hij niet de enige is die buiten komt. We hebben namelijk data verzameld over hoeveel wandelaars, hardlopers en fietsers we daar zijn tegen gekomen. Soms is de drempel te hoog om te beginnen met bewegen en/of hardlopen, om ons concept of te sluiten geven we inzicht dat maar liefst een xx% tijdens Corona is begonnen met hardlopen. Dus doe jij mee?
  
![Schermafbeelding 2020-12-04 om 09 37 41](https://user-images.githubusercontent.com/55492381/101141311-6b289680-3614-11eb-94f1-24b510278e3e.png)

## Schetsen
![IMG_2932](https://user-images.githubusercontent.com/55492381/101141088-1553ee80-3614-11eb-884c-920803d2bf04.JPG)
![IMG_2933](https://user-images.githubusercontent.com/55492381/101141103-1b49cf80-3614-11eb-9535-cd4bf1745ecd.JPG)


## Omgeving
![omgeving1](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F727b3711-50ab-4916-8ced-b4e3b397c3f7%2FWhatsApp_Image_2020-12-02_at_14.22.29_(5).jpeg?table=block&id=9101da77-3a61-4e56-957c-3a3041b85ade&width=3200&userId=4e74fb72-df84-4d65-bc49-463be6453161&cache=v2)  

![omgeving2](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F11279259-3d02-44a0-adf1-b1eca8990645%2FWhatsApp_Image_2020-12-02_at_14.22.29_(4).jpeg?table=block&id=19f7f08e-1fc3-4d83-a1ba-1f65cec4a202&width=3200&userId=4e74fb72-df84-4d65-bc49-463be6453161&cache=v2)  

![omgeving3](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F949e5f34-76f3-4f33-a6f8-18f30a37f785%2FWhatsApp_Image_2020-12-02_at_14.22.29_(3).jpeg?table=block&id=f2d019f7-d698-476a-90e6-bc9ff875a6bb&width=3200&userId=4e74fb72-df84-4d65-bc49-463be6453161&cache=v2)  

![omgeving4](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F16b18624-a1a2-49e1-975a-fe5b1b3b088e%2FWhatsApp_Image_2020-12-02_at_14.22.29_(2).jpeg?table=block&id=0d73fba9-e266-4b2a-9cbd-40a1e5d34f53&width=3200&userId=4e74fb72-df84-4d65-bc49-463be6453161&cache=v2)  

![omgeving5](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Fa51629b9-9cd9-42e6-ab6b-6e995ff4278b%2FWhatsApp_Image_2020-12-02_at_14.22.29.jpeg?table=block&id=1ea041e9-699c-4e4a-af3f-6141e6926b92&width=3200&userId=4e74fb72-df84-4d65-bc49-463be6453161&cache=v2)  

![omgeving6](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Fca623702-1708-494b-a851-39f5f775c256%2FWhatsApp_Image_2020-12-02_at_14.22.29_(1).jpeg?table=block&id=38966b03-f4c4-4c28-8082-3047b308c01c&width=3200&userId=4e74fb72-df84-4d65-bc49-463be6453161&cache=v2)  



