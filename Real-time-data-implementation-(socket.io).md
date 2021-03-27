#16 - Implement real-time data with socket.io

# Socket.io

Socket.io maakt real-time communicatie mogelijk, door middel van code aan de server-side en de client-side van je applicatie. Beide stukken code praten met elkaar om ervoor te zorgen dat jouw berichten aankomen bij degene waar je mee praat.

## Hoe installeer ik Socket.io?

Socket.io is te installeren door deze ["Getting started" tutorial](https://socket.io/get-started/chat) te volgen. Voor nieuwe gebruikers, zoals ikzelf, kan dit nog best lastig worden.

Allereerst installeert u socket.io als node module met de command ```npm install socket.io```. Hierna zet u de volgende code in uw index.js:
```Javascript
const app = require('express')();
const http = require('http').Server(app);
const io = require('socket.io')(http);

io.on('connection', (socket) => {
  console.log('a user connected');
});
```

Het vervolgens verbinden met de socket client, een client library die aan de client-side wordt ingeladen, wordt gemakkelijk beschreven door een script tag neer te zetten die het bestand "socket.io.js" ophaalt. Bij mij kreeg ik hier het eerste probleem, de file kon niet gevonden worden.

Na zoeken en meerdere bronnen geraadpleegd te hebben ben ik op de volgende afspeellijst geattendeerd die u [hier](https://youtube.com/playlist?list=PL4cUxeGkcC9i4V-_ZVwLmOusj8YAUhj_9) kan vinden. In deze tutorial, waarvan ik video 3 en 4 heb gebruikt, wordt haarfijn uitgelegd waarom er gekozen is voor deze specifieke code is in vergelijking met wat socket.io zelf in hun eigen tutorial en hoe deze code zijn werk doet.

Hierna heeft u een werkende socket.io implementatie in uw applicatie.

## Eigen keuzes

Naast het kiezen voor hoe de data weergegeven wordt in tegenstelling tot de video's, namelijk zonder handle/nickname bij een bericht omdat het een 1 op 1 gesprek is, heb ik ook de keuze gemaakt om toch het concept van de chatroom te pakken in plaats van een chatgesprek.

In de tijd die ik had nadat ik tegen het probleem aangelopen ben dat ik de connectie maar niet voor elkaar kreeg, heb ik gekozen voor de chatroom omdat dit in de video's al uitgelegd werd. Hierdoor was de drempel laag voor mij in te stappen en kon ik dit makkelijker in mijn tijd kwijt. Als ik gekozen had voor een chatgesprek voor 2 personen alleen, had ik dit naar mijn mening niet op tijd afgekregen. Als ik dit toch af gekregen had durfde ik ook niet met zekerheid te zeggen of ik dit ook goed uit kon leggen.