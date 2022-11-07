## Analyseren

Bij het analyseren van deze opdracht zag ik dat we de development lifecycle moesten gebruiken bij het accessible maken van de website die we hebben gemaakt voor the-client. Ik maak deze website voor Vini-Mini en heb de user-story #11 gekozen: Als ouder wil ik bij het openen van Mijn Vini Mini persoonlijk advies behorende bij de betreffende dag kunnen lezen, zodat de kans op een allergische reactie bij mijn kind kleiner wordt. 

Om verder te gaan met ontwerpen en bouwen wil ik eerst weten wat er verbeterd moet gaan worden aan de website die ik nu heb gemaakt, daarvoor ga ik een aantal tests uitvoeren. Ik begin met het doen van een lighthouse test, en heb daarna een aantal handmatige tests uitgevoerd. Mijn bevindingen hiervan kan je hier vinden:

[Lighthouse Test](https://github.com/r20222/all-human-accessible-website/wiki/Lighthouse-test)

[Handmatige tests](https://github.com/r20222/all-human-accessible-website/wiki/Handmatige-tests)

In het kort samengevat zijn de volgende punten die ik wil verbeteren/aanpassen:

* duidelijker welk item met tab geselecteerd is. (gedaan/ moet nog wel mooi gemaakt worden op mobiel mode)
* Een uitklap menu maken die werkt.
* alt leeg laten bij de plaatjes in de blauwe blokken. (gedaan)
* in de desktop versie van nav moet 'menu' niet hoorbaar zijn, en in mobiel versie moet alleen 'menu' hoorbaar zijn. (dit lijkt vanzelf te zijn opgelost, hij zegt het nu niet meer)
* screenreader moet het welkomstbericht en de notificatie voorlezen, ook al zijn deze niet klikbaar.(gedaan, ik heb het tabbaar gemaakt, leest het nu voor)
* Misschien is het leuk om bij het hoveren van de blauwe blokken een iets andere kleur geven zodat het nog duidelijker is dat het klikbaar is. (gedaan)
* Misschien is het handig om 'klik hier' op de blauwe blokken te schrijven, zodat het duidelijker klikbaar is ook als je niet hovert. (gedaan)
* Misschien de items in de blauwe blokken underlinen. (gedaan)
* voeg main toe (gedaan)
* voeg footer toe (gedaan)
* eventueel de div woorden in list items veranderen om het netter te maken (let op padding is dan 0).
* De kleinere p tekst in de header moet iets groter/duidelijker, evt kleuraanpassing om voldoende te krijgen(donkerzwart ofzo?). (gedaan, gewoon groter gemaakt)
* De kleinere p letters in de blauwe vakken moeten groter/duidelijker(ook in mobiel versie), evt kleuraanpassing om voldoende te krijgen(donkerzwart ofzo?). (gedaan, heb ook dikker montserrat lettertype gekozen.)
* De tekst van de navigatie bovenin moet ook groter of duidelijker. (gedaan)
* De kleinere letters met de gele achtergrond moet duidelijker/groter. (gedaan)
* Op mobiel mode moet de grote tekst in de blauwe blokken duidelijker/groter. (gedaan)
* De selection kleur aanpassen zodat tekst duidelijker leesbaar wordt.(gedaan)

## Ontwerpen

Omdat ik er bij de vorige sprint review niet bij was vanwege mijn hersenschudding, kon ik helaas nog niet gaan ontwerpen met feedback van Vini Mini. Daarom heb ik zelf gekeken wat ik in ieder geval nog wil aanpassen en veranderen. Ik vond de mobiele versie van de website nog niet mooi dus heb 2 snelle schetsen gemaakt:

![IMG_20221103_121733 2504](https://user-images.githubusercontent.com/101579892/199708317-4f68e396-0dfb-4412-9369-35b7ed498d3c.jpg)
![IMG_20221103_121738 2505](https://user-images.githubusercontent.com/101579892/199708374-7bb724d3-ea83-4d58-a9fb-4d530da4da42.jpg)

Ik vond het idee van mijn 2e schets wel mooi en ben die gaan uitwerken in mijn code.

## Bouwen

* Duidelijker maken welk item met tab geselecteerd is.

Bij dit punt heb ik veel geleerd over focus. Je kan bijvoorbeeld een duidelijkere kleur geven rond het geselecteerde item met de volgende code:

```CSS
nav > ul > li:focus-within {
    border: 6px solid #182A42;
}
```

Ook kan je een gefocussed item van kleur laten veranderen, en het ook iets groter laten worden door het margin te geven zoals in het codevoorbeeld hieronder:

```CSS
.woorden > div > a:focus {
    background-color: #B2DECD;
    margin:20px;
}
```
Hiermee ben ik voor nu even tevreden, wel zou het mooier zijn als hij iconen of logo's selecteert dat de focus helemaal om het plaatje heengaat. Maar daar kijk ik later nog eens naar.


***

Door het groter en duidelijker maken van mijn teksten werden de blauwe blokken heel ongelijk in hoogte en breedte. Dit vond ik lelijk en heb uiteindelijk de oplossing gevonden door de container (in dit geval class="woorden") een heigth en een width mee te geven.


***


Bij het uitwerken van mijn mobiele telefoon schets ben ik op kleine problemen terecht gekomen, bijvoorbeeld dat er een witte leegruimte was aan de rechterkant, dit heb ik weten te veranderen door de header position:absolute te geven. Verder wilde ik eigenlijk om het blauwe vak een andere kleur blauw, om en om. Maar dit lukte niet zoals ik wilde dus heb ik 3 kleuren blauw gebruikt nu. Ik heb :nth-of-child gebruikt om dit effect te krijgen. bekijk de code hieronder:

```CSS
 .listitem:nth-child(1) {
        background-color: #D6F0F1;
    }
    .listitem:nth-child(2) {
        background-color: #72AFA6;
    }
    .listitem:nth-child(3) {
        background-color: #D6F0F1;
    }
    .listitem:nth-child(4) {
        background-color: #72AFA6;
    }
```

Ik heb geprobeerd om een duidelijke focus om het logo te krijgen en om de iconen in de nav, dit is helaas nog niet zoals ik wil. Maar heb wel uiteindelijk deze focus van specifiek deze items kunnen aanpassen door ze een class te geven. Ik heb daarna in de css deze code gegeven. helaas gaat de focus niet netjes om het logo heen.

```CSS
.focuslogo:focus-within {
    border: 3px solid #182A42;
    padding:30px;
    border-radius: 47px;
}
```

Later is het wel gelukt om de focus er goed omheen te krijgen met de volgende code:

```CSS
.focuslogo:focus-within {
    position:fixed;
    border: 6px solid #182A42;
    background-color: #FAC6B8;
    top:2%;
    left:43px;
    padding:55px;
    border-radius: 0px;
}
```

***

Bij de blauwe blokken had ik steeds 2 lijnen als ik het met tab gefocust had. Dit vond ik erg lelijk en ik dacht dat dit kwam doordat de browser misschien een standaard waarde had om een lijntje om links heen te plaatsen. Ik wilde deze omlijning weghalen. Ik wist niet hoe ik dit kon bereiken, gelukkig heeft een klasgenoot mij kunnen helpen. Ik heb dit uiteindelijk weg kunnen halen met outline. ik heb de volgende code toen gebruikt:

```CSS
a:focus {
    outline: none;
}
```


## Integreren

Ik heb mijn code steeds gepushed en staat online op: [R20222 Vini Mini](https://r20222.github.io/all-human-accessible-website/)

## Testen

Ik heb heel veel getest. Door mijn vele mediaqueries heb ik na bijna elke verandering getest of het goed responsive was. Ook heb ik getest of het nog goed leesbaar was op verschillende apparaten. Soms was de tekst ergens onder verdwenen dus ging ik het daarna weer aanpassen.