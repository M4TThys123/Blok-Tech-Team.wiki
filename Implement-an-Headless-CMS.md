# Headless CMS


## Wat is een CMS
Wanneer je content op een website wil aanpassen heb je 2 manieren code schijven of gebruik maken van een CMS (Content management system). Een CMS is een manier om makkelijk informatie aan te passen zonder dat je informatie nodig hebt van code. Een bekent CMS is Wordpress omdat dit voor komt in veel verschillenden website.

![Wordpress](saasd)


## Wat is een Headless CMS
Een headless CMS zit niet vast aan de website je kan deze bijvoorbeeld laten draaien op een anderen server. Het voordeel dat het CMS niet vast zit is wanneer je 10 websites maakt deze allemaal de zelfden CMS pagina kunnen gebruiken waardoor de websites kleiner zijn en sneller werken.

## sanity
Ik heb gebruik gemaakt van sanity.io als headless CMS omdat deze goede documentatie heeft je een query makkelijk kan testen voor een beginner en het overzichtelijk is gemaakt voor gebruikers.

### Testen met vision
Wanneer je gaat naar /vision kom je op een plek waar je een query kan maken en testen of dit werkt. ```*``` betekent dat je alles selecteert in de database wanneer je alleen de games wil zien type je ```*[_type == 'games']```. Meestal heb je niet alle data nodig op je website en pak je meestal alleen de belangerijksten informatie. In onze app had ik alleen de titel en de afbeelding url nodig en roep je dit op met:

```*[_type == 'games']{name, 'posterUrl': poster.asset->url}```

## Instaleren sanity
Sanity in terminal installeren.

```npm install -g @sanity/cli``` 

Activeren van sanity

```sanity init``` 

Ga naar de map.

```cd headlesscms``` 

Starten van de server.

```npm start``` 

Nu heb je een server gestart waarbij je het CMS kan zien met een eigen poort nummer http://localhost:3333.




https://www.sanity.io/

packetich installeren
npm install -g @sanity/cli

packich activeren
sanity init

inloggen met een account

▪ cd /mnt/d/School/Blok-Tech-Team/headlesscms, then:
▪ sanity docs to open the documentation in a browser
▪ sanity manage to open the project settings in a browser
▪ sanity help to explore the CLI manual
▪ sanity start to run your studio

http://localhost:3333

deployed https://games.sanity.studio/desk

## bronnen
https://www.youtube.com/watch?v=32RP-sG1njE
https://www.sanity.io/docs/presenting-images
https://www.sanity.io/docs/query-cheat-sheet