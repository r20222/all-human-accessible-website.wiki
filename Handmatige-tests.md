## Handmatige keyboard test

Tijdens het tabben door mijn website was niet altijd duidelijk welk item er geselecteerd was. Dit moet duidelijker.
Ook werkt het menu nog niet, maar dat moet ik sowieso nog maken.

## Screenreader test

Ik ben door mijn website gegaan met de screenreader en vond het onhandig dat de plaatjes onderaan in de blauwe vakjes hardop werden genoemd. Ik denk dat dit onnodig is en verwarrend kan zijn. Ik denk dat ik dit kan oplossen door de alt="" leeg te laten.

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

H elementen zijn altijd bold, dus dit is een grote size tekst.

h1 = 32px

h2 = 24px


**Contrast normal-size text:**

De kleinere normale zwarte tekst met witte achtergrond krijgt een onvoldoende, de contrast ratio moet 4,5:1 zijn maar is hier 2,1:1.
De kleinere letters op de blauwe vakjes krijgen een dikke onvoldoende en is nergens geslaagd uit de test gekomen. het contrast ratio zou minimaal 4.5:1 moeten zijn maar is in dit geval 2:1. De text van de navigatie bovenin is ok niet voldoende en moet iets duidelijker.
Dit moet worden aangepast:

* De kleinere p tekst in de heading moet iets groter/duidelijker, evt kleuraanpassing om voldoende te krijgen(donkerzwart ofzo?).
* De kleinere p letters in de blauwe vakken moeten groter/duidelijker, evt kleuraanpassing om voldoende te krijgen(donkerzwart ofzo?).
* De tekst van de navigatie bovenin moet ook groter of duidelijker.

**Contrast grote tekst:**

De zwarte tekst op de witte achtergrond krijgen een AAA beoordeling.

De zwarte grote tekst op de gele achtergrond bij de notificatie krijgt ook een AAA beoordeling, het contrast ratio is hier 16,8:1 en moet minimaal 3:1 zijn omdat het grote tekst is. De grotere letters op de blauwe vakjes krijgen ook een AAA beoordeling, de contrast ratio moet hier ook 3:1 zijn en is 7,9:1. 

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