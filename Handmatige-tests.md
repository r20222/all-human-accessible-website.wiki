## Handmatige keyboard test

Tijdens het tabben door mijn website was niet altijd duidelijk welk item er geselecteerd was. Dit moet duidelijker.
Ook werkt het menu nog niet, maar dat moet ik sowieso nog maken.
Dit moet ik aanpassen/maken:

* duidelijker welk item met tab geselecteerd is.
* Een uitklap menu maken die werkt.

Het uitklap menu is misschien te maken met select?
![image](https://user-images.githubusercontent.com/101579892/198885039-eaebdbf6-263f-47b3-ad0e-30f9da1f7f6c.png)

Deze website heb ik gevonden over de focus van tab elementen: [focus css](https://robertmarshall.dev/blog/focus-style-css-for-keyboard-navigation/)


## Screenreader test

Ik ben door mijn website gegaan met de screenreader en vond het onhandig dat de plaatjes onderaan in de blauwe vakjes hardop werden genoemd. Ik denk dat dit onnodig is en verwarrend kan zijn. Ik denk dat ik dit kan oplossen door de alt="" leeg te laten. Ook noemde de screenreader bij de grote desktop versie het kopje menu voor terwijl die alleen zichtbaar/hoorbaar moet zijn in mobiel mode. Ook word door de screenreader de notificatie van de dag niet voorgelezen, ik denk dat dit komt omdat het geen link is, maar dit moet wel voorgelezen worden omdat dit heel belangrijk is, net zoals het welkomsbericht.
Dit moet ik aanpassen:

* alt leeg laten bij de plaatjes in de blauwe blokken.
* in de desktop versie van nav moet 'menu' niet hoorbaar zijn, en in mobiel versie moet alleen 'menu' hoorbaar zijn.
* screenreader moet het welkomstbericht en de notificatie voorlezen, ook al zijn deze niet klikbaar.

## Interactive elements

Het is belangrijk dat klikbare items makkelijk te onderscheiden zijn niet klikbare items. Op mijn Vini-Mini website zou dit nog wel beter kunnen. Je kan op dit moment de klikbare items herkennen door over de items te hoveren, als het klikbaar is veranderd de cursor in een handje. Verder kan je ook wel zien dat het menu uitklapbaar is (dat moet ik nog maken) door de v'tjes. 

* Misschien is het leuk om bij het hoveren van de blauwe blokken een iets andere kleur geven zodat het nog duidelijker is dat het klikbaar is.
* Misschien is het handig om 'klik hier' op de blauwe blokken te schrijven, zodat het duidelijker klikbaar is ook als je niet hovert.
* Misschien de items in de blauwe blokken underlinen.

## Headings and landmarks

Het is belangrijk om goed gebruik te maken van headings en landmarks omdat dit structuur geeft aan je website waardoor bijvoorbeeld screenreaders makkelijk door je website kunnen navigeren van bijv. de nav naar de main enz. Op mijn website heb ik hier gebruik van gemaakt, ik heb een nav, header en gebruik h1 en h2 elementen. Dit moet ik nog toevoegen: 

* main
* footer
* eventueel de div woorden in list items veranderen om het netter te maken (let op padding is dan 0).

## Color contrast

Voor deze tests heb ik het programma color contrast analyser gebruikt. 

(nog even controleren welke grote en normale teksten zijn.)
![image](https://user-images.githubusercontent.com/101579892/198563443-cec02d2e-4fc3-4293-bc68-95f15ca47948.png)
[W3](https://www.w3.org/WAI/WCAG21/quickref/?versions=2.1&showtechniques=141)
![image](https://user-images.githubusercontent.com/101579892/198874384-00341f92-6e9e-4bf0-bdcc-12ef56a54e0a.png)
[W3](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html)

1em = 16px

H elementen zijn altijd bold.

h1 = 32px

h2 = 24px

p = 16px

18pt = 24px

14pt = 18,5px

Dit betekent dat h1 en h2 op zn minst 18pt zijn, dus grote teksten. 

Wat ik voor waarden heb ingesteld:

_**Mijn grote teksten:**_

h2(grotere tekst in notificatie), span(datum), de kleinere tekst in de gele notificatie, de grotere woorden in de blauwe blokken, het menu op mobiel mode, op mobiel mode de grotere tekst in blauwe blok.

_**Mijn kleine teksten:**_

de kleinere tekst in de blauwe vakken, kleine tekst in blauwe blok op mobiel mode, de kleinere p tekst onder de h1, en de navigatie items.


***

Ik heb h2 een waarde gegeven van 1,7em, dit is 27,2px. dus alsnog grote tekst.

span(datum) heb ik een font-size gegeven van 25px, is ook grote tekst.

De kleinere tekst in de gele notificatie is 1,5em, dus 24 px, is dus ook een grote tekst.

de kleinere tekst in de blauwe vakken is 0,4em dus 6,4 px, dus is hele kleine tekst.

De grotere woorden in de blauwe blokken zijn 2em, dus 32px. dus dit is grote tekst.

het menu op mobiel mode is 1,5em, 24px dus grote tekst.

op mobiel mode is de grotere tekst in blauwe blok 80% van 2em(32px) dus 25,6, alsnog grote tekst.

Hier is de kleine tekst in blauwe blok 80% van 6,4px, dus 5,12px, dus extreem klein.


***


**Contrast normal-size text:**

De kleinere normale zwarte tekst met witte achtergrond krijgt een onvoldoende, de contrast ratio moet 4,5:1 zijn maar is hier 2,1:1.
De kleinere letters op de blauwe vakjes krijgen een dikke onvoldoende en is nergens geslaagd uit de test gekomen. het contrast ratio zou minimaal 4.5:1 moeten zijn maar is in dit geval 2:1. De text van de navigatie bovenin is ook niet voldoende en moet iets duidelijker.
Dit moet worden aangepast:

* De kleinere p tekst in de heading moet iets groter/duidelijker, evt kleuraanpassing om voldoende te krijgen(donkerzwart ofzo?).
* De kleinere p letters in de blauwe vakken moeten groter/duidelijker(ook in mobiel versie), evt kleuraanpassing om voldoende te krijgen(donkerzwart ofzo?).
* De tekst van de navigatie bovenin moet ook groter of duidelijker.

**Contrast grote tekst:**

De zwarte tekst op de witte achtergrond krijgen een AAA beoordeling. De zwarte grote tekst op de gele achtergrond bij de notificatie krijgt ook een AAA beoordeling, het contrast ratio is hier 16,8:1 en moet minimaal 3:1 zijn omdat het grote tekst is. De iets kleinere letters op deze gele achtergrond krijgt een onvoldoende, 3,3:1, is opzich goed voor grote tekst, maar kan echt beter en krijgt dus allen 2 A's. Het menu op mobiel mode krijgt een voldoende AAA. De grotere letters op de blauwe vakjes krijgen ook een AAA beoordeling, de contrast ratio moet hier ook 3:1 zijn en is 7,9:1. Op mobiel mode krijgt deze tekst een AA dus dat kan veel beter. De span(datum) komt met AAA uit de test.
Dit moet worden aangepast:

* De kleinere letter met de gele achtergrond moet duidelijker/groter.
* Op mobiel mode moet de grote tekst in de blauwe blokken duidelijker/groter.


**contrast iconen:**

Deze is goed gevonden, alleen bij het logo icoon is de contrast niet goed. Het blauwachtige Mini heeft te weinig contrast. Dit is mijn resultaat:

Voorgrond: #7BB2AC
Achtergrond: #FFFFFF
Contrastverhouding: 2,4:1
1.4.3 Contrast (Minimum) (AA)
    Niet geslaagd voor grote en normale tekst.
1.4.6 Contrast (Versterkt) (AAA)
    Niet geslaagd voor grote en normale tekst
1.4.11 Contrast van niet-tekstuele content (AA)
    Niet geslaagd voor onderdelen van de gebruikersinterface en grafische objecten.

**Input elements:**

Deze heb ik nog niet dus kan ik nog niet checken.

**Overlappende text met images of videos:**

Dit heb ik niet staan op mijn website.

**Selection colors:**

De selection colors zijn niet helemaal goed door de test gekomen, de contrast verhouding is hier 3,6:1. Dus ik zou die aan moeten passen naar een andere kleur. 

![image](https://user-images.githubusercontent.com/101579892/198558476-18b744a6-b575-4372-8e13-a1b70c3e54a9.png)

Dit is mijn resultaat:
Voorgrond: #318CD6
Achtergrond: #F9FDFD
Contrastverhouding: 3,5:1
1.4.3 Contrast (Minimum) (AA)
    Enkel geslaagd voor grote tekst. Niet geslaagd voor normale tekst.
1.4.6 Contrast (Versterkt) (AAA)
    Niet geslaagd voor grote en normale tekst
1.4.11 Contrast van niet-tekstuele content (AA)
    Geslaagd voor onderdelen van de gebruikersinterface en grafische objecten.

Dit moet ik aanpassen:

* De selection kleur aanpassen zodat tekst duidelijker leesbaar wordt.

Na het aanpassen van de selection color ziet het er zo uit, het komt goed uit mijn color contrast test:
![image](https://user-images.githubusercontent.com/101579892/199228488-d2c75eb4-1546-4b8e-a589-d0f8966f3fa6.png)

deze selection color heb ik gekozen van de vini mini kleuren uit het brandboek.