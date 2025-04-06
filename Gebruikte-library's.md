voor dit project hebben we verschillende library's gebruikt hieronder is een lijst met de library's en een korte samenvatting wat ze doen.
* ejs
EJS stelt ons in staat om template-pagina’s te maken voor o.a. de head, header en footer. Dit maakt het hergebruik van code makkelijk en overzichtelijk.
* cors
Deze library zorgt ervoor dat onze backend als een soort API door de frontend gebruikt kan worden. Dit maakt communicatie tussen frontend en backend mogelijk, ook als ze op verschillende domeinen draaien.
* bcryptjs
Bcrypt wordt gebruikt om wachtwoorden te hashen voordat ze in de database worden opgeslagen. Dit verhoogt de veiligheid van gebruikersgegevens aanzienlijk.
* express
De kern van onze server. Hiermee definiëren we routes en zorgen we ervoor dat verschillende pagina’s en functionaliteiten bereikbaar zijn.
* express-session
Met deze library kunnen we gebruikers sessies toewijzen. Zo weten we bijvoorbeeld of een gebruiker is ingelogd en kunnen we toegang tot pagina’s beperken.
* helmet
Helmet zorgt ervoor dat externe scripts of kwaadaardige elementen niet zomaar onze site kunnen beïnvloeden. Het verhoogt de algemene veiligheid van de applicatie.
* list.js
Deze gebruiken we op de "opgeslagen artiesten" pagina om lijsten dynamisch te kunnen filteren.
* xss
Deze library schoont gebruikersinvoer op door verdachte tekens of scripts te filteren. Zo voorkomen we mogelijke XSS-aanvallen.
* mongodb
Dit is de database waarin wij gebruikers en hun opgeslagen favorieten bewaren. Via deze library kunnen we data opslaan en weer ophalen
* multer
Hiermee kunnen gebruikers een profielfoto uploaden. Deze foto wordt tijdelijk opgeslagen, ingelezen, en uiteindelijk in de database opgeslagen.
* request
Gebruikt om de token van de TMDB API op te halen via de backend. Hierdoor kunnen we filmgegevens veilig ophalen.
* dotenv
In dit bestand slaan we gevoelige gegevens zoals wachtwoorden en tokens op. Hierdoor worden deze niet zichtbaar in de code of op de server.
* swiper.js
Dit gebruiken wij voor de image carousel op de homepagina.
