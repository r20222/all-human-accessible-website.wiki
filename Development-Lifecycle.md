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

## Integreren

Ik heb mijn code steeds gepushed en staat online op: [R20222 Vini Mini](https://r20222.github.io/all-human-accessible-website/)

## Testen