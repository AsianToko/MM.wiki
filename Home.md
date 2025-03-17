# Welkom bij de wiki van Movie Matching! 

## Wat gaan we in deze wiki laten zien?
In deze wiki gaan wij ons process vastleggen van hoe wij onze Movie Matching website maken.

Ons team bestaat uit Julius, Lam, Susan en Mats. We hebben ook een simpele taak verdeling gemaakt waar we ons graag aan willen houden, maar uiteraard zullen we elkaar ook helpen op andere gebieden als er iets niet lukt of waar meerdere mensen voor nodig zijn.

Mats: Back & frontend,
Julius: Backend,
Lam: Back & frontend,
Susan: Frontend (Teamleider)

## Coding Standards
We hebben als team natuurlijk een aantal coding standards. We hebben als team samen gekeken naar wat wij makkelijk vinden.

### Formatter
We gebruiken de 'Prettier code formatter' extension op VScode. Hierin zijn er al een aantal dingen geregeld. 

We hebben een line limit van 80. Zo hebben we geen eindeloos lange zinnen.
Prettier voegt automatisch een punt comma toe aan het einde van de zin.
Onze tab width neemt automatisch 2 spaces in beslag.

### Classes en ID's
Verder hebben we besloten dat wanneer je een class of ID aanmaakt, deze altijd in het engels is. Hierdoor is er een makkelijke consistentie in de code.

### Comments
Bij ingewikkelde code voegen we altijd comments toe om extra uitleg te geven aan onze mede-codeerders. Bij een blok code zet je de comment erboven, bij een enkele regel code zet je (als dit past) de comment ernaast.

### Mappen en bestanden
Alle bestanden die je toevoegt hebben een logische naam die herkenbaar is voor iedereen.

De mappenstructuur is hetzelfde als hoe we dat in de lessen hebben geleerd.
<img width="173" alt="Screenshot 2025-03-17 at 12 45 27" src="https://github.com/user-attachments/assets/78689d0e-e021-40f4-abd2-0226aa0bd238" />




## Brainstormen van onderwerp
Wij zijn begonnen met het brainstormen van ideeën door allemaal individueel onze eigen onderwerpen te noteren. Vervolgens zijn wij aan de hand van de resultaten op het onderwerp "Films" gekomen.
<img width="881" alt="Screenshot 2025-02-28 at 16 08 40" src="https://github.com/user-attachments/assets/f1126a5f-e0ba-4ab6-9086-1fbee2c96f18" />

## Concept
“Movie Matching” is een website waarop gebruikers gepersonaliseerde aanbevelingen van films kunnen krijgen om ze te ondersteunen bij het kiezen van een film. Daarnaast kunnen gebruikers door het toevoegen van vrienden verschillende aanbevelingen krijgen gebaseerd op beide de gebruikers’ voorkeur. Komt er binnenkort een film uit? Dan stuurt “Movie Matching” een notificatie naar iedereen die er mogelijk interesse in zou hebben en kunnen deze mensen gemakkelijk via de site een datum kiezen om de film te kijken.

## Doelgroep
Ons concept zal voornamelijk gericht zijn op bioscoop bezoekers, met nadruk op mensen die samen met vrienden naar de bioscoop willen gaan. De website is bedoeld om gebuikers een makkelijke manier te geven nieuwe films te vinden om samen met andere geïnteresseerde vrienden te kijken.

## Gebruikerseisen
- Aanbevelingen krijgen gebasseerd op zijn eigen voorkeuren.
- Voorkeuren snel kunnen bijwerken.
- Met vrienden een datum kunnen afspreken om de film te bekijken.
- Beknopte samenvattingen krijgen van de voorgestelde films.
- Films opslaan op een 'want to watch' lijst.

## Job Stories
- Wanneer de gebruiker een account maakt, wil hij films en genres kunnen selecteren en bijwerken om een gepersonaliseerde aanbeveling te krijgen.
- Wanneer de gebruiker een film zoekt om te kijken, wil hij snel aan de hand van enkele filters een kleine selectie aan films aanbevolen krijgen om zonder veel tijd te besteden een film kan kiezen.
- Wanneer een nieuwe film uitgebracht wordt, wil de gebruiker een melding krijgen als de film hem mogelijk zou interesseren om op de hoogte te blijven van de nieuwste releases.
- Wanneer de gebruiker een nieuwe film aanbevolen krijgt, wil hij vroegtijdig een overzicht krijgen van vrienden die ook geïnteresseerd zijn in de film om op tijd een datum te kunnen afspreken de film te gaan kijken.
- Wanneer de gebruiker een film heeft gezien, wil hij deze film kunnen beoordelen om een nauwkeurigere aanbeveling te krijgen.
- (Wanneer de gebruiker de site bezoekt, wil hij een statistiek zien van al zijn bekeken films om bij te houden wat hij allemaal al heeft bekeken.)

## Wireframes
Nadat wij het concept hebben uitgewerkt zijn wij begonnen aan het ontwerpen van de website in Figma. Wij hebben wireframes gemaakt voor de belangrijkste pagina's en functionaliteiten om wat richtlijnen te creëren waaraan wij ons kunnen houden tijdens de start van het coderen. (zie onderstaande afbeeldingen).


##  Eerste code
Nu we ons idee hebben, gaan we al meteen een VScode bestand aanmaken met alle benodigde onderdelen. Denk dan bijvoorbeeld aan MongoDB, Express en EJS. Ook gebruiken we alvast wat code die we eerder hebben gemaakt om zo een redelijke basis neer te leggen. We hebben de MongoDB werkend gekregen zodat je nu een account kan maken, en in kan loggen. Ook krijg je meteen een berichtje te zien met je eigen gebruikersnaam. Ook is er gelet op error codes.

## Verder met de code
In week 2 is Julius vooral aan de slag gegaan met het opzetten van ESLint, en met de API.

Mats heeft ondertussen gewerkt aan de detailpagina en de nav-bar boilerplates. Op de detailpagina komt te staan welke film het is, additionele informatie over de film zelf en welke acteurs hierin spelen. Dit ziet er op dit moment zo uit:
<img width="1728" alt="Screenshot 2025-03-06 at 23 27 03" src="https://github.com/user-attachments/assets/daefec19-86f7-4472-96cd-aa2b210b358a" />
Dit is uiteraard nog niet helemaal uitgewerkt, maar het zou een goed beeld moeten geven van ons idee.
