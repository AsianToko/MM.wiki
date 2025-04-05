Hoi! Dit is mijn verslag voor Project Tech. Hierin laat ik zien wat ik heb gedaan, en welke keuzes ik heb gemaakt. Het is de eerste keer dat ik met databases en eigenlijk iets in de backend ga werken. In de eerste weken leren we vooral over de theorie en doen we praktische opdrachten om deze theorie toe te passen. De uitdaging wordt natuurlijk om dit toe te passen op ons eigen project, maar dat maakt het natuurlijk juist leuk! 

# 1. Oriënteren en begrijpen
## Gebruikersbelangen
Ik heb aan een aantal vrienden die binnen onze doelgroep passen gevraagd wat hun nodig zouden hebben bij een website zoals die van ons. Hieruit kwamen een aantal ideeën die we ook hebben uitgewerkt in onze job stories.

## Technische Analyse
### MongoDB
Julius en ik zijn samen aan de slag gegaan met het maken en opzetten van de database met MongoDB. Hierbij hebben we veel verschillende bronnen moeten raadplegen om dit goed werkend te krijgen, zoals ChatGPT maar ook de documentatie op de MongoDB website zelf. Maar dit is ons uiteindelijk wel goed gelukt. We kunnen nu een inlog naam en wachtwoord opslaan in de database. We zijn tijdens dit process natuurlijk ook een paar keer vastgelopen, maar dit konden we vaak oplossen door vragen te stellen aan mede-studenten en door gebruik te maken van AI (al werkt dit nog niet perfect). Dit was mijn eerste keer dat ik met een database aan de slag ging, en het was best wel veel om alles in een keer te snappen.

## Sessions
Samen met Julius heb ik gekeken naar hoe dit werkt. We hadden allereerst de documentatie van express sessions geraadpleegd.

we kwamen er toen ook achter dat je in een .env bestand een secret moet hebben nadat dit gedaan was ben ik met Mats aan de slag geweest om wat we in de les hebben geleerd toe tepassen nadat we de code hadden toegevoegd aan ons server.js bestand zijn gaan kijken of het werkte dit hebben we gedaan door inloggen met een account dan weer uitloggen en dan weer inloggen
vertel over opslaan films in database

### Multer
Ik heb mij tijdens dit project ook bezig gehouden met Multer. Ik heb ervoor gezorgd dat je met Multer een profielfoto kunt toevoegen aan je account. Zo hebben Julius en ik het samen voor elkaar gekregen om de profielfoto's te uploaden en lokaal op te slaan. Na het raadplegen van de Multer handleiding en ChatGPT is het ons ook gelukt om deze niet lokaal, maar via de MongoDB database op te slaan. Hierdoor kun je dus ook daadwerkelijk je profielfoto behouden wanneer je de website afsluit en weer opstart. We hebben dit ook getest door in te loggen op verschillende laptops op hetzelfde account, en ja hoor, de profielfoto bleef zichtbaar.

Dit is de code waarmee ik Multer werkend heb gekregen in de JavaScript, gemaakt met de hulp van ChatGPT die in dit geval erg handig was.
<img width="1128" alt="Screenshot 2025-04-04 at 13 21 21" src="https://github.com/user-attachments/assets/35416bd6-b41f-4237-9e8e-962a6bfaac07" />

### API
Nadat Julius onderzoek heeft gedaan naar de API, hebben we samen gekeken hoe we dit konden implementeren en testen in onze site. Samen hebben Julius en ik een functie geschreven om zo de API aan te kunnen spreken. Dit hebben we in een los .js bestand gezet omdat dit anders erg druk werd in onze server.js. 
<img width="1507" alt="Screenshot 2025-04-04 at 13 40 10" src="https://github.com/user-attachments/assets/c56af97e-48cb-43c4-a689-a3f9afe8588c" />



# 2. Verbeelden en conceptualiseren
## Conceptontwikkeling
We hebben gezamenlijk een brainstorm sessie gehouden waarin we onze vier persoonlijk favoriete onderwerpen opschreven, en deze daarna met elkaar hebben vergeleken. Er zat eigenlijk bij iedereen een onderwerp in die we allemaal leuk vonden, en dat was in dit geval films.
<img width="881" alt="Screenshot 2025-02-28 at 16 08 40" src="https://github.com/user-attachments/assets/f1126a5f-e0ba-4ab6-9086-1fbee2c96f18" />

## Visueel Communiceren 
Tijdens ons project heb ik mij bijna niet bezig gehouden met het maken van schermschetsen. Ik heb af en toe natuurlijk wel wat input gegeven over bepaalde kleuren, afmetingen of overall look & feel, maar ik had hier niet de leiding in.

## Stijlgids
Ik heb voor ons project een stijlgids gemaakt waarin precies alle benodigde basis info in staat voor het maken van onze website. Zo heb ik het lettertype, verschillende lettergrootte en kleuren aangegeven met de juiste hex codes zodat dit niet fout kan gaan.
![sijlgids-projecttech](https://github.com/user-attachments/assets/2993c64c-ee67-47a8-b10a-9a21b3432217)


# 3. Prototypen
## Prototypeontwikkeling
Ik heb mij tijdens dit project dus beziggehouden met zowel frontend als backend. 
### Frontend
In de frontend heb ik veel gewerkt met EJS. Ik heb de templates voor de footer en de header gemaakt, en de detailpagina volledig uitgewerk. In de header heb ik een werkende zoekbalk en linkjes naar de inlog/registreer pagina en naar de homepagina.
De werkende zoekbalk was nog best ingewikkeld om werkend te krijgen met onze API. Daarom heb ik hulp gevraagd aan Chatgpt om mij hier bij te helpen. Ik heb een apart .js bestand aangemaakt speciaal voor de search functie, zodat dit wat overzichtelijker is.
<img width="493" alt="Screenshot 2025-04-04 at 14 28 00" src="https://github.com/user-attachments/assets/0e601278-b89d-4d58-93cf-e49996dda002" />
<img width="1684" alt="Screenshot 2025-04-05 at 23 05 30" src="https://github.com/user-attachments/assets/2d208519-d27f-4dd5-aaf9-2fce95eaf1ca" />


Inlog/account aanmaken scherm met css


In deze eerste weken heb ik dus ook een basis layout gemaakt in HTML en CSS met verschillende placeholders om zo gemakkelijk later onze content erin kunnen zetten. Ook heb ik gewerkt met EJS. Ik heb verschillende tutorials en artikels bekeken en gelezen om dit zo goed mogelijk te kunnen doen. Hierbij heb ik natuurljk ook gekeken hoe vergelijkbare sites dit hebben aangepakt en hier wat onderzoek naar gedaan, en dit toegepast in mijn eerste template. Deze kan uiteraard nog veranderen naarmate onze front-ender een compleet design klaar heeft, en wanneer we het er over eens zijn. 

### Backend




## Documentatie


We hebben als groepje een aantal coding standards opgesteld waar we ons aan moeten gaan houden. Dit hebben we gedaan zodat de code overal ongeveer hetzelfde in elkaar zit, ondanks dat dit misschien door iemand anders is geschreven. Zo gebruiken we bijvoorbeeld de 'Prettier: code formatter' om de code er als een geheel uit te laten zien. 

Ik heb veel gewerkt aan het maken van de detail pagina van de films. Ik heb ervoor gezorgd dat zowel de posters van de films, als de titel en andere belangrijke details zichtbaar werden gemaakt. Zo heb je dus een overzicht van de film zelf inclusief een korte beschrijving van de film. Ook heb ik een apart deel toegevoegd met de verschillende acteurs/actrices van de films. Ik heb ervoor gezorgd dat dit geen eindeloos lange lijst wordt door het een scrollable list van te maken in pure CSS.

Julius en ik hebben daarna gekeken naar hoe we films konden opslaan in je account. Julius had. het voor elkaar gekregen dit werkend te krijgen, waarna ik aan de slag ging met het maken van de opslaan knop.
<img width="1728" alt="Screenshot 2025-03-28 at 14 21 54" src="https://github.com/user-attachments/assets/6399bd78-73c6-4de5-9866-00d70939e5c5" />


# 4. Evalueren
## Productfeedback

# 5. Samen Ontwerpen
## Feedback op teamrol

## Hulp Vragen

# 6.1 Georganiseerd Ontwerpen
## Projectplanning

## Verslaglegging

# 6.2 Professioneel Ontwerpen
## Zelfreflectie

## Presenteren

# 8.1 Vakkundig Ontwerpen
## Standaarden
