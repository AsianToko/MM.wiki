Hoi! Dit is mijn verslag voor Project Tech. Hierin laat ik zien wat ik heb gedaan, en welke keuzes ik heb gemaakt. Het is de eerste keer dat ik met databases en eigenlijk iets in de backend ga werken. In de eerste weken leren we vooral over de theorie en doen we praktische opdrachten om deze theorie toe te passen. De uitdaging wordt natuurlijk om dit toe te passen op ons eigen project, maar dat maakt het natuurlijk juist leuk! 

# 1. Oriënteren en begrijpen
## Gebruikersbelangen
Ik heb aan een aantal vrienden die binnen onze doelgroep passen gevraagd wat hun nodig zouden hebben bij een website zoals die van ons. Hieruit kwamen een aantal ideeën die we ook hebben uitgewerkt in onze job stories.

## Technische Analyse
### MongoDB
Julius en ik zijn samen aan de slag gegaan met het maken en opzetten van de database met MongoDB. Hierbij hebben we veel verschillende bronnen moeten raadplegen om dit goed werkend te krijgen, zoals ChatGPT maar ook de documentatie op de MongoDB website zelf. Maar dit is ons uiteindelijk wel goed gelukt. We kunnen nu een inlog naam en wachtwoord opslaan in de database. We zijn tijdens dit process natuurlijk ook een paar keer vastgelopen, maar dit konden we vaak oplossen door vragen te stellen aan mede-studenten en door gebruik te maken van AI (al werkt dit nog niet perfect). Dit was mijn eerste keer dat ik met een database aan de slag ging, en het was best wel veel om alles in een keer te snappen.

### Sessions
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
Tijdens ons project heb ik mij bijna niet beziggehouden met het maken van schermschetsen. Ik heb af en toe natuurlijk wel wat input gegeven over bepaalde kleuren, afmetingen of overall look & feel, maar ik had hier niet de leiding in.

## Stijlgids
Ik heb voor ons project een stijlgids gemaakt waarin precies alle benodigde basis info in staat voor het maken van onze website. Zo heb ik het lettertype, verschillende lettergrootte en kleuren aangegeven met de juiste hex codes zodat dit niet fout kan gaan. Zo is het voor iedereen duidelijk hoe de site zou moeten voelen.


![sijlgids-projecttech](https://github.com/user-attachments/assets/2993c64c-ee67-47a8-b10a-9a21b3432217)


# 3. Prototypen
## Prototypeontwikkeling
Ik heb mij tijdens dit project dus beziggehouden met zowel frontend als backend. Ik was dus vaak bezig met verschillende aspecten van de website.

### Frontend
In de frontend heb ik veel gewerkt met EJS. Alles wat ik hiervoor nodig had heb ik in de lessen geleerd. Ik heb de templates voor de footer en de header gemaakt, en de detailpagina volledig uitgewerkt. In de header heb ik een werkende zoekbalk en linkjes naar de inlog/registreer pagina en naar de homepagina.
De werkende zoekbalk was nog best ingewikkeld om werkend te krijgen met onze API. Daarom heb ik hulp gevraagd aan ChatGPT om mij hier bij te helpen. Dit werkte eigenlijk beter dan ik had verwacht omdat ChatGPT meteen wist hoe je films en series aan kon spreken in onze API. Dit was echt handig omdat dit via de API handleiding van TMDB dit niet makkelijk te achterhalen was. Ik heb een apart .js bestand aangemaakt speciaal voor de search functie, zodat dit wat overzichtelijker is.
<img width="493" alt="Screenshot 2025-04-04 at 14 28 00" src="https://github.com/user-attachments/assets/0e601278-b89d-4d58-93cf-e49996dda002" />
<img width="1684" alt="Screenshot 2025-04-05 at 23 05 30" src="https://github.com/user-attachments/assets/2d208519-d27f-4dd5-aaf9-2fce95eaf1ca" />

Verder heb ik ook het inlog/registreer formulier aangemaakt en gestyled en deze werkend gekregen met het opslaan van gebruikersnamen wachtwoorden in de database.

Ik heb veel gewerkt aan het maken van de detail pagina van de films. Ik heb ervoor gezorgd dat zowel de posters van de films, als de titel en andere belangrijke details zichtbaar werden gemaakt. Zo heb je dus een overzicht van de film zelf inclusief een korte beschrijving van de film. Ook heb ik een apart deel toegevoegd met de verschillende acteurs/actrices van de films. Ik heb ervoor gezorgd dat dit geen eindeloos lange lijst wordt door het een scrollable list van te maken in pure CSS.

Julius en ik hebben daarna gekeken naar hoe we films konden opslaan in je account. Julius had het voor elkaar gekregen dit werkend te krijgen, waarna ik aan de slag ging met het maken van de opslaan knop in css.
![Screenshot 2025-04-06 at 01 34 21](https://github.com/user-attachments/assets/d0c3b4ed-e393-4a1c-95ff-a10a3f7692f0)

snippits van de CSS:

<img width="259" alt="Screenshot 2025-04-06 at 01 36 16" src="https://github.com/user-attachments/assets/72bca548-0a1c-4c68-aa42-4e7706824f90" />

<img width="468" alt="Screenshot 2025-04-06 at 01 36 49" src="https://github.com/user-attachments/assets/84f1f127-accb-4a86-bb9c-b50c83a1f20e" />

Verder heb ik er natuurlijk voor gezorgd dat de buttons een hover hebben zodat de gebruiker ook weet dat je er wat mee kan, ook een cursor: pointer; is overal gebruikt.

### Backend
In de backend heb ik veel gewerkt met routes. Zo heb ik verschillende routes aangemaakt voor de homepagina, registratiepagina, loginpagina, accountpagina, uploaden van profielfoto, films opslaan/verwijderen, detailpagina en uitloggen. Zo, dat zijn er nogal een aantal.

Voor de homepagina heb ik een route gemaakt die gegevens ophaalt van de TMDB API en deze toont op de homepagina. Voor de login/registratie pagina heb ik ook twee aparte routes aangemaakt die de formulieren toont voor het aanmaken van een account of het inloggen hiervan. Hierbij wordt het wachtwoord en de gebruikersnaam gecontroleerd tegen de opgeslagen versie in de database.

<img width="689" alt="Screenshot 2025-04-06 at 02 08 50" src="https://github.com/user-attachments/assets/c1e9d260-3434-4dfc-81ef-fc987ad26f24" />

De route voor de account-pagina zorgt ervoor dat de gebruikersgegevens worden getoond, inclusief de profielfoto en de opgeslagen films.

Ik heb ook een route gemaakt voor zowel het toevoegen als het verwijderen van films uit je favorieten lijst op je account. Deze route zorgt ervoor dat de movieID, title en poster path worden opgeslagen in een array in de database.

<img width="415" alt="Screenshot 2025-04-06 at 02 13 53" src="https://github.com/user-attachments/assets/2b8d828c-3e0f-484e-8444-c4a6b72fc040" />

Ook heb ik me dus bezig gehouden met Multer om zo een profielfoto toe te kunnen voegen. Het implementeren van Multer zelf was eigenlijk niet heel ingewikkeld en ging volgens plan. Helaas ging het integreren niet zo goed. Ik heb Multer laat in ons process nog toegevoegd om zo de site wat aantrekkelijker te maken. Dit lukte eerst goed door de profielfoto te tonen op de account-pagina, boven de opgeslagen films en account details. Helaas werd er daarna een stuk code gepushed waardoor dit niet meer werkte. Ik heb met meerdere studenten geprobeerd dit probleem op te lossen en dat lukte tot op zekere hoogte. Ik kan nu wel weer de profielfoto aanpassen, maar ik kan deze totaal niet meer op de juiste positie krijgen, wat ik ook maar probeer. Zowel in de CSS als in de HTML is er niks wat mij erop wijst wat er fout gaat. Ik heb ook de hulp van AI ingeschakeld, maar helaas had de AI ook geen oplossing voor mijn probleem. Het was al te laat in het process om dit nog recht te zetten, dus de looks zijn niet perfect, maar het systeem zelf werkt wel. Het lukt ook om de profielfoto's op te slaan in de database.

<img width="817" alt="Screenshot 2025-04-06 at 01 57 57" src="https://github.com/user-attachments/assets/afe75a8d-3bbd-44b9-811c-4f6e9be40408" />
<img width="605" alt="Screenshot 2025-04-06 at 02 00 42" src="https://github.com/user-attachments/assets/02605b87-588a-48a6-be8c-6740913c61d2" />

## Documentatie
Ik heb voor dit project niet aan de ReadMe gezeten, dus hier kan ik helaas niet veel over vertellen.

# 4. Evalueren
## Productfeedback
Tijdens ons proces heb ik regelmatig samen met een andere teamgenoot gevraagd aan verschillende mensen om ons heen wat ze van ons product vonden. We vroegen ze hierbij ook om eventuele tips die ze voor ons hebben. Zo hebben we best een aantal keer gehad dat we even net niet lekker wisten hoe iets gepositioneerd moest worden, dus vroegen we het aan mensen om ons heen. Deze gaven dan vaak een duidelijke voorkeur inclusief een onderbouwing voor deze voorkeur. Zodra de keuze door iemand was gemaakt, vroegen we aan andere mensen of ze het hier dan ook mee eens waren. Deze feedback namen we dan op in onze notities zodat we dit duidelijk voor ons hadden.

Verder heb ik ook nog ons testplan gemaakt waarin we vragen en opdrachten hebben om zo onze website te evalueren a.d.h.v. andere testpersonen:
![Screenshot 2025-04-06 at 22 07 40](https://github.com/user-attachments/assets/4aa1205e-9e79-4da7-a182-b44802747ff6)


# 5. Samen Ontwerpen
## Feedback op teamrol
Ik heb regelmatig aan mijn teamgenoten gevraagd wat ze van mij, en mijn werk vinden. Ik krijg vaak positieve reacties, en ze vinden het fijn dat ik bij zowel de backend, als bij de frontend. erg betrokken ben. Ik heb natuurlijk ook feedback aan mijn teamgenoten gegeven, waarin ik wel heb aangegeven dat het soms allemaal wat sneller, maar vooral actiever kan. Het was vaak erg rustig aan de tafel en er werd veel 'pauze' gehouden. Gelukkig werd hier ook echt naar geluisterd en is het in de loop van tijd echt beter geworden. Ook hebben we het er nog met elkaar over gehad dat het niet erg is om vragen te stellen en dat je er niet bang voor hoeft te zijn. We zijn er dus voor elkaar!

## Hulp Vragen
Ik heb regelmatig de docenten om hulp gevraagd bij specifieke problemen waar mijn teamgenoten en ik tegenaan liepen. Vaak probeerde we eerst hulp te vragen aan medestudenten, maar als deze ons niet verder konden helpen vroegen we het vaak ook nog aan een AI zoals ChatGPT. Maar omdat ChatGPT niet altijd consistent is in zijn antwoorden moesten we dus soms vragen stellen aan de docenten. Deze hebben mij al een paar keer echt uit de problemen geholpen als ik echt ergens niet uitkwam. Als ik om hulp heb gevraagd krijg ik vaak ook een extra duidelijke uitleg over wat er fout is gegaan en hoe ik dit de volgende keer zelf kan proberen op te lossen.

# 6.1 Georganiseerd Ontwerpen
## Projectplanning
In ons project hebben we met issues gewerkt. Dit zorgde ervoor dat iedereen een duidelijk overzicht had in zijn of haar taken. Ik vond dit zelf heel prettig omdat je dan altijd op de hoogte was van wat iedereen aan het doen was. verder hebben we natuurlijk altijd gecommuniceerd via WhatsApp waarin we elkaar vragen konden stellen, maar ook aan konden geven wanneer we iets hadden gepushed of wanneer anderen iets moesten pullen. 

## Verslaglegging
Als ik eerlijk ben zijn we als team niet sterk begonnen aan onze verslaglegging. We waren vaak te laks of te lui om de wiki meteen te updaten na een les bijvoorbeeld. Dit heeft er voor gezorgd dat we pas veel later alles moesten doen, waardoor dit eigenlijk een veel grotere taak werd dan nodig. Ik neem dit dus mee naar de volgende keer dat ik tussentijds een verslag moet maken, om dit zo snel mogelijk bij te werken omdat de stof dan ook nog vers in je hoofd zit.

# 6.2 Professioneel Ontwerpen
## Zelfreflectie
Het lastigste aan dit project vond ik toch het werken in teams (Al zou je denken dat de stof het aller moeilijkste zou zijn). Het was de eerste keer dat we op zo'n soort manier in een team aan het werk gingen en dat was vaak toch nog best ingewikkeld. We hadden wel verschillende afspraken gemaakt over dat iedereen werkt op zijn of haar eigen brach, maar dit bleek al snel lastiger dan gedacht. Als je iets aan het maken was wat kon conflicteren met iemands anders code, was het vaak lastig om dit makkelijk op te lossen. Gelukkig konden we dit wel vaak samen met elkaar oplossen zonder al te veel gedoe. Ook het communiceren wanneer je iets nieuws gedaan hebt en dat hebt gepushed was soms lastig. Het was wel eens dat je nog op een iets oudere code versie aan het werk was, en dat iemand een nieuwe versie had gepushed, waardoor je code weer door elkaar werd geschud. 

Ik ben op technisch gebied wel erg vooruit gegaan. Ik heb in deze korte 9/10 weken veel meer geleerd voor mijn gevoel dan dat ik in een normaal blok leer, en daar ben ik ook wel trots op. Het was lastig om er in te komen, maar naarmate de weken zich vorderde kwam ik er steeds lekkerder in en kreeg ik echt de smaak te pakken. Ik heb tijdens dit project ook gebruik gemaakt van AI en ik heb hier wel een wisselvallige mening over. In verschillende situaties heeft het mij echt goed geholpen, zoals bij bugfixes o.i.d. Maar er zijn ook een aantal situaties geweest waarbij ik helemaal niks aan AI heb gehad. Maar dat hielp mij wel bij het vragen aan docenten of andere studenten. Die geven vaak een heel ander inzicht en leggen het vaak op een wat menselijkere manier uit, waardoor je ook echt makkelijker begrijpt waar het over gaat.

Ik heb toch ook nog veel tijd gespendeerd aan het documenteren van bijvoorbeeld deze wiki. Ik vind documenteren altijd al een van de lastigere dingen van de vakken, omdat ik het lastig vind om precies te weten wat ik nou moet zeggen. Ik heb wel iets meer inzicht gekregen hierin dankzij dit vak, al blijft het toch altijd tricky.

Ik heb het gevoel dat ik tijdens dit project toch best vaak 'de leiding' nam. Ik was vaak degene die samenvat wat er nog gedaan moet worden en hoe we dit volgens mij het beste kunnen aanpakken. Ook heb ik een aantal keer mijn team een beetje wakker moeten schudden om ze bezig te houden.

Maar deze ervaringen hebben mij wel veel geleerd. Het komt natuurlijk veel voor dat samenwerken niet perfect verloopt en zo gaat het nou eenmaal, ook in de echte wereld. Ik kan dus mijn inzichten zeker wel goed gebruiken voor toekomstige projecten en hier beter op inspelen (niet alleen teamprojecten overigens).


## Presenteren
Tijdens de verschillende feedbacksessies die ik heb gehad heb ik meerdere keren gepresenteerd waar ik mee bezig ben geweest de afgelopen keren. Ik laat de code zien, en ik laat de site zelf zien om zo mijn voortgang te visualiseren aan de mensen die meekijken.

Ook heb ik tijdens deze presentaties feedback gekregen over wat ik precies moest laten zien in bijvoorbeeld deze persoonlijke wiki. Na de feedback is dit wel duidelijker geworden, maar toch vind ik het nog steeds lastig om hier echt een goede houvast bij te hebben. Ik gebruik nu de rubric hiervoor, maar ik had graag wat meer duidelijkheid willen hebben in wat er exact in deze wiki zou moeten.

# 8.1 Vakkundig Ontwerpen
## Standaarden
Ik heb tussentijds en aan het einde via Lighthouse nog een performance test gedaan, en deze kwam er eigenlijk best wel redelijk uit. We scoren op alle onderdelen meer dan 80%, waar ik erg tevreden mee ben.
<img width="530" alt="Screenshot 2025-04-05 at 22 55 02" src="https://github.com/user-attachments/assets/1dc020e8-c135-4c66-99cb-f399298aa072" />

Verder hebben we natuurlijk gewerkt met coding standards(deze kun je terugvinden in de teamwiki). Ik heb deze opgezet redelijk aan het begin van het project zodat het duidelijk was hoe alles gestructureerd moest worden, en aan welke regels iedereen zich moest houden.
![Screenshot 2025-04-06 at 03 15 06](https://github.com/user-attachments/assets/603b0fd7-f968-4176-bb26-651444e05cac)

