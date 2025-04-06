# Oriënteren en begrijpen

## Technische analyse

tijdens de eerste paar weken ben ik veel gaan onderzoeken gedaan. Het eerst ben ik gaan kijken naar websites die lijken op ons idee voor inspiratie er waren veel websites die dit al deden uiteindelijk heb ik een paar dingen gekozen per website wat leuk zou kunnen zijn voor ons project. Voor de technische analyze heb ik de huiswerk opdrachten gedaan en die gaven ook meer informatie die ik nodig had. Naast me onderzoek ben ik aan de slag gegaan met het onderzoeken van library's zouden kunnen werken in ons project. De library's waar ik mee heb gewerkt zijn Bcrypt, XSS, Sessions.


### API

voor me technische analyze heb ik onderzoek gedaan naar welke api het beste zou zijn voor ons project ik kreeg toen de tip van een vriend om de api van The movie database te gebruiken omdat deze veel lijkt op de api van IMDB het enige verschil is dat hij gratis is. Daarna ben ik door de documentatie gegaan van de api om te zien wat je allemaal zou kunnen doen met de api toen dit gedaan was ben ik samen met Mats gaan testen of we de api konden aanspreken. toen dit werkte ben ik een functie gaan schrijven samen met een vriend om de api aantekunnen spreken en dat we niet alles in ons server.js bestand zouden hebben. 

### Bcrypt
Om ervoor te zorgen dat de wachtwoorden van de gebruikers veilig zouden zijn heb ik bcrypt toegevoegd dat zorgt ervoor dat je wachtwoord word gehashed naast dit heb ik wat salting voor extra beveileging toegevoegd hierdoor kan je niet meer het wachtwoord zien van de gebruiker alleen een Hash om te testen of dit goed werkte heb ik samen met Mats een form gemaakt waarin je een account zou kunnen aanmaken daaruit kwam dat het goed werkte want je kon niet meer het wachtwoord zien vanuit de database.
![image](https://github.com/user-attachments/assets/c8d80ae8-d2d8-4d81-9f36-c36ee86ca550)

### Sessions
voor de sessions ben ik samen met Mats gaan kijken hoe we dit moeten doen toen kwamen we bij de documentatie van express sessions.
we kwamen er toen ook achter dat je in een .env bestand een secret moet hebben nadat dit gedaan was ben ik met Mats aan de slag geweest om wat we in de les hebben geleerd toe tepassen nadat we de code hadden toegevoegd aan ons server.js bestand zijn gaan kijken of het werkte dit hebben we gedaan door inloggen met een account dan weer uitloggen en dan weer inloggen

![image](https://github.com/user-attachments/assets/abde4d3f-1fac-4f9d-bd55-09c059f9d487) 


# Conceptualiseren en verbeelden

## conceptontwikkeling
Samen met het team zijn we gaan brainstormen over hoe we ons project wilde gaan maken. ik kwam met het idee om een sort IMDB temaken met als hoofdoel mensen te kopellen aan films die ze waarschijnlijk leuk zouden vinden aan de hand van wat de gebruiker heeft aangevenen welke genre leuk lijkt. toen we hadden bestloten om met mijn idee verder tegaan hebben we de keuze gemaakt om het prototypen movie matchen te noemen



# Prototyping

## API

Ik ben met mats gaan kijken hoe we de populairste films kunnen zien op ons ejs template dit lukte eerst niet want we wisten niet hoe we de api moesten aan spreken er was wel documentatie beschikbaar voor de api maar die was niet altijd duidelijk dus hebben we gevraagd aan chatgpt hoe we het zouden moeten aanspreken 
![image](https://github.com/user-attachments/assets/f3f03d9b-54b5-45f1-bec7-62fee2ffe6e3)

toen kregen we dit als voorbeeld waarna we het ietsjes beter begrepen en hebben we ons ejs template aangepast zodat we de films konden zien
![image](https://github.com/user-attachments/assets/08372f9a-541d-45e7-bb73-f397c40dfa07)

## routes

### film opslaan
we wilden graag dat je films kon opslaan op je account. Dit heb ik samen met mats gedaan. We hebben gebruik gemaakt van post hierdoor werd de film opgeslagen op je account hierdoor werden je films ook opgeslagen in de database dus als je zou uitloggen en dan weer zou inloggen zou je weer je opgelagen films moeten kunnen zien. de opgeslagen films werden in een array gestopt.
![image](https://github.com/user-attachments/assets/e3b7f8d5-5e66-46cd-b3c5-75cba83211f8)

ook hebben we een error toegevoegd om er voor te zorgen dat als je niet ingelogd bent en een film wilt opslaan je een error krijgt die zegt dat je ingelogd moet zijn om een film te kunnen opslaan.
![image](https://github.com/user-attachments/assets/96e67412-7c25-41be-9f18-73dae72cbf0e)


## readme

Aan het eind van het project ben ik de readme gaan opzetten in de readme wilde we hebben hoe je zelf het project zou kunnen installeren om er verder aan te werken ook wilde we ons toekomst plannen er in hebben zodat mensen weten welke richting we op wilde gaan en daar misschien mee aan de slag konden.



# evalueren

Toen we een werkend prototypen hadden ben ik aan de slag gegaan met peer reviews om een nieuwe idee te krijgen en mogelijke dingen die niet vriendelijk zouden zijn uit het prototypen halen. uit de peer reviews kwam dat de website een bioscoop gevoel gaf wat goed aansluiten op ons idee. 
wat we als feedback mee kregen was dat de films iets meer uit elkaar machten en dat de pijlen in de carusel een andere kleur moeten hebben zoals goudkleurig zodat ze beter opvallen ook hadden we niet een duidelijke manier om terug te gaan naar het overzicht van films vanuit de detail pagina.

Toen dit gedaan was ben ik de veranderingen weer gaan testen met de zelfde mensen. Om te zien wat ze er nu van vinden daaruit kwam dat het er nu beter uitzag en ook een duidelijkere flow heeft.

# Samen ontwerpen

## feedback op teamrol
ik vroeg regelmattig aan team genoten en aan andere klas genoten wat ze van mijn werk vonden. Ze vonden het ook fijn dat ik de grootste gedeeltes van de back-end op me had genomen. Zelf gaf ik soms wat feedback op me teamgenoten waarin ik soms zij dat het net wat sneller kon want er waarin momenten waar het een beetje vast loopte.

## hulp vragen
ik heb wanneer ik vast loopte help gevraagd aan vrienden en klas genoten en als die het niet wisten of aan een docent of chatgpt. me vrienden hebben me zeker veel geholpen chatgpt heeft me met mixed resultaten ook wel geholpen maar ik merkte wel dat ik hem vaak in een hele specefieke richting op moest sturen om te krijgen wat ik echt wilde.

# Georganiseerd ontwerpen

## Projectplanning
In het begin van het project hebben we afgesproken dat we duidelijk zouden comuniceren met elkaar waar iedereen nu mee bezig is zo word er niet dubbel gewerkt een iets. Als iets af is dan stuurde we een appje in de groeps app om te laten weten dat het af was en gemerged kon worden met de main branch als het gemerged was dan werd dit ook gezegd en als er merge conflicts waren die aandacht nodig hebben word dit ook gezegd. voor mij was dit een fijna manier want je maakte niet onnodig veel dingen aan en iedereen wist wel wat die moest doen.


## Verslaglegging

dit was voor mij best moeilijk want ik zat helemaal in de code en vergat vaak dat ik ook nog aan de wiki moet werken dit is in de laatste 2 weken wel iets verbeterd maar moest daardoor wel veel meer doen aan me wiki wat iets meer werk druk mee gaf

# Professioneel ontwerpen

## Zelfreflectie
tijdens het project zijn we in teams van 4 aan de slag gegaan met code dit was niet nieuwe voor mij maar wel weer wennen aan github pushen en pullen. ik wist wat mijn rol was en ben daar goed mee bezig geweest er waren soms wel wat opstakels met merge conflicts maar die werden wel opgelost. als ik echt niet uitkwam met code dan heb ik dit gevraagd aan of vrienden die meer verstand ervan hebben of aan chatgpt chatgpt gaf vershillende resultaten soms had ik er echt wat aan en soms moest ik iets verder duiken met de prompts die ik gaf om echt het antwoord te krijgen die ik wilde. wel vind ik het jammer van me zelf dat ik zo laat ben begonnen met me wiki want dit gaf onnodige stress en werk druk wat niet zou hoeven

## presenteren
tijdens de feedback sessies heb ik mijn werk laten zien waar ik dan ook weer nuttige feedback op heb gekregen zo kreeg ik een beeld of ik in de juiste richting ging of dat ik een andere richting op moet kijken.


# Vakkundig ontwerpen
tijdens het project heb ik me bezig gehouden met veiligheid in de website. Hiervoor heb ik Bcrypt gebruikt en daaraan heb ik dan ook nog wat salting toegevoegd voor de extra beveiliging voor het aanmaken van een account ook.

In de laatste week ben ik gaan kijken of er comments staan waar die nodig zijn zoals waar we chatgpt hebben gebruikt.



