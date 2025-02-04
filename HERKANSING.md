# Rare landcodes/namen uitsluiten

Dit was een slordigheidsfoutje van mij. Ik had alle landcodes die ik bij de datafetchen gebruikt, zonder er goed naar te kijken of er geen rare namen zijn. Nadat ik de api goed had bestudeerd zag ik dat er ook landcodes zijn die eigenlijk geen landen zijn, maar werelddelen of gemiddeldes. Deze codes heb ik eruit gehaald, want ik wil alleen landen tonen: 

<img width="1086" alt="Scherm­afbeelding 2025-02-04 om 13 24 33" src="https://github.com/user-attachments/assets/56ae2536-881e-49b1-b59c-61154d3be5a4" />


# live zetten van mijn proxy server

Een van de punten waardoor ik dit vak moest herkansen was dat mijn data niet werd weergegeven op de site. Alleen op mijn laptop werkte het wel want de server stond alleen live op mijn local host. Dus ik moet de proxy server online zetten. Deze proxy server heb ik nodig om de CORS problemen die ik ondervind bij het verkrijgen van de data uit mijn api, te omzeilen. 

Ik ben als volgt te werk gegaan: 

<img width="1680" alt="Scherm­afbeelding 2025-02-01 om 22 06 34" src="https://github.com/user-attachments/assets/01e6be70-e978-4ecd-9a25-af07f0de40dc" />

Ik ben begonnen met het maken van mijn-proxy project waarin ik de proxy.js heb staan en alle andere benodigde documenten die voor vercel en voor een server nodig zijn. Vervolgens ben ik begonnen met het deployen. Ik heb de verkregen link van mijn project in de zoekbalk geplaatst. Ik was benieuwd of het werkte en of ik dus een .json api te zien kreeg. maar helaas was dat niet het geval: 

ik kreeg deze foutmelding:

<img width="1680" alt="Scherm­afbeelding 2025-02-02 om 12 06 35" src="https://github.com/user-attachments/assets/3c3af0f9-559a-40b7-9a33-8bc322605017" />

en ook deze foutmelding: 

<img width="1680" alt="Scherm­afbeelding 2025-02-02 om 11 31 05" src="https://github.com/user-attachments/assets/5ca0f793-2c87-4802-a261-658faf617270" />

Ik ben gaan kijken naar mijn code en mijn code klopte volgensmij. Ik heb vevolgens chatgpt gevraagd of het mijn code kan verbeteren en dat heeft het gedaan. Verder mijn site weer tig deployen, maar steeds komt de 404 error in beeld. 

Bij de 404 error kun je op de error klikken en kijken op de site van vercel waar het probleem aan ligt. Ik heb de info gelezen en besloot nummer 1 te gaan checken.....

<img width="1680" alt="Scherm­afbeelding 2025-02-02 om 12 11 59" src="https://github.com/user-attachments/assets/99a430d9-3d21-4683-83c3-8bce0262efc4" />

Ik ging mij zelf afvragen of de url die mijn terminal gaf wel klopt. Dit klopte wel, maar wat ik wilde is natuurlijk een api in .json formaat dus ik voegde aan de url api/proxy.js --> https://mijn-proxy-qvsa6qe7x-zoufffs-projects.vercel.app/api/proxy.js (dit is mijn werkende proxy server). En ik was zo blij dat ik wat zag op het beeld:

<img width="1680" alt="Scherm­afbeelding 2025-02-02 om 12 17 02" src="https://github.com/user-attachments/assets/768c47fd-95bf-459c-96b7-7c8821d3ea71" />

ik heb vervolgens in mijn tech-track project in de fetch.js de url van de api veranderd naar https://mijn-proxy-qvsa6qe7x-zoufffs-projects.vercel.app/api/proxy.js: 

<img width="1680" alt="Scherm­afbeelding 2025-02-02 om 12 23 18" src="https://github.com/user-attachments/assets/b22a31ea-9bcc-4c11-aeec-7a7b45644bfc" />

en ik zag op de site in de colsole.log een bekende fout..... de cors probleem. Aangezien ik dus eerder deze probleem had, wist ik al waar het probleem lag. Het lag aan de code van de proxy.js. Omdat mijn proxy server niet direct functioneerde op vercel had al het een en ander veranderd aan de code. Nadat de cors probleem zich weer voordoet heb ik de code verander, gedeployed en gechecked of het in de eerste instantie functioneerde op vercel als server en vervolgens gekeken of mijn tech track project de data goed weergeeft met de proxy server die online staat:

verbeterede code en gedeployed naar vercel:

<img width="1680" alt="Scherm­afbeelding 2025-02-02 om 13 56 20" src="https://github.com/user-attachments/assets/43de6ff5-144e-46ec-bd31-8213dc8db23c" />

<img width="1680" alt="Scherm­afbeelding 2025-02-02 om 13 57 28" src="https://github.com/user-attachments/assets/11623632-3b27-4f8b-b9e5-9c0c957e73d3" />


checken of de api werkt op mijn tech-trech project:

<img width="1680" alt="Scherm­afbeelding 2025-02-02 om 14 01 27" src="https://github.com/user-attachments/assets/9c753bed-c247-44ae-af64-1090f10eed95" />


Ik heb cors header toegevoegd om het cors probleem op te lossen. vervolgens heb ik aangegeven in de cors header dat 'https://tech-track-mocha.vercel.app' een vertrouwde site is die dus info mag halen van de api. in de code van de fetching heb ik de url van de proxy server die online staat ingevoerd. Nadat ik alles netjes heb gedeployed werkte alles eindelijk. 

# Kleuren toevoegen aan de balken

Ik heb een colorscale toevoegd zodat de balken kleuren naar de value (leeftijd levensverwachting) dat dus tussen rood en groen in zit (code van les):

<img width="1479" alt="Scherm­afbeelding 2025-02-04 om 13 15 48" src="https://github.com/user-attachments/assets/4858dfe7-ce0f-4f1b-af16-fd3c0303eec8" />

# leeftijd levensverwachting minder decimalen

Eert waren de leeftijden van de levensverwachting 5 decimalen achter de comma. Ik heb het ingekort naar 2 decimalen, want het was niet zo overzichtelijk:

<img width="231" alt="Scherm­afbeelding 2025-02-04 om 13 18 43" src="https://github.com/user-attachments/assets/686401ea-b90d-4520-8b25-6ae8bd87df63" />

# Label drop down menu aangepast

De label had de naam "filter op locatie" wat niet duidelijk was voor de gebruiker. Dus ik heb de tekst veranderd naar "filter op werelddeel".

<img width="209" alt="Scherm­afbeelding 2025-02-04 om 13 27 51" src="https://github.com/user-attachments/assets/9c935841-ff3d-4f7c-b7ab-8fd1b2acdf3b" />


# Meer componenten maken

Nog een punt waardoor ik dit vak moest herkansen is alles in een component maken. De reden waarom ik dit had gedaan is omdat ik veel problemen ervaarde bij het maken van componenten en heb dus verder hier geen aandacht aan besteed. 

Ik heb weer geprobeerd componenten te maken maar ik kwam de volgende problemen tegen:

Ik heb van de titel een component gemaakt, maar nadat ik het naar vercel ging deployen kreeg ik een 500 internal error. 

<img width="1680" alt="Scherm­afbeelding 2025-02-03 om 21 35 42" src="https://github.com/user-attachments/assets/cc7405e4-fc9b-434e-92e8-d963441c9837" />

ik ben gaan kijken wat deze error betekent en ik kwam op het volgende:

- Fout in de import of export
- Verkeerde bestandsnaam of pad
- Problemen bij het builden/deployen

Dit is de code van de componenten:

<img width="1680" alt="Scherm­afbeelding 2025-02-03 om 21 38 41" src="https://github.com/user-attachments/assets/6a2c2037-7d74-4b58-8baa-03c8157c0a98" />

<img width="1680" alt="Scherm­afbeelding 2025-02-03 om 21 39 26" src="https://github.com/user-attachments/assets/1c62de32-ccbb-4451-8b59-57ba3297feea" />

Na wat aan de code te hebben veranderd blijkt het tot te liggen aan de code van de component title. ik wilde het jaartal dynamisch maken met code maar dit geeft een error 500. Dus ik voeg gewoon handmatig het jaartal in van het nieuwste jaar waarvan data te vinden is van de api.


Zo ziet het er nu uit. Het heeft nog wat werk aan de vormgeving nodig:

<img width="1680" alt="Scherm­afbeelding 2025-02-03 om 21 43 25" src="https://github.com/user-attachments/assets/a5f64aa8-2e48-425a-8df1-1dd693fa3159" />

Ik heb van alle control functies een aparte component gemaakt, maar deze componenten werken niet. de zoekfunctie werkt niet, sorteren werkt niet en filteren werkt niet: 

<img width="1680" alt="Scherm­afbeelding 2025-02-03 om 22 20 42" src="https://github.com/user-attachments/assets/e6072d79-ead6-47a4-a798-bbba9c88901e" />

het is heel lastig, want ik had alles binnen 1 component gedaan en nu moet ik als het ware het ontleden en in een aparte component plaatsen. Dat lukt nog wel, maar er komt telkens weer een 500 error op de pagina. Ik ga me richten op de zoekbalk funtie en kijken hoe ik deze werkende krijg en waar het probleem aan ligt. 

code van de component ziet er zo uit:

<img width="1680" alt="Scherm­afbeelding 2025-02-03 om 22 50 44" src="https://github.com/user-attachments/assets/be4a9aee-e6e6-44a2-bffd-1899fa33b9f3" />


Deze code die eigenlijk bij de component search hoort zit nog in mijn hoofdcomponent. Deze moet ik plaatesen in de search component. 

<img width="1680" alt="Scherm­afbeelding 2025-02-03 om 22 51 44" src="https://github.com/user-attachments/assets/db9428f6-cbd8-41a4-a262-aaaef82ef8d7" />

Ik ervaarde veel problemen met mijn site na het uploaden. Elke keer nadat ik de javascript plaats in een apart component dan werkt de pagina niet en krijg ik een 500 error. Dus moet het liggen aan de code en het linken met mijn hoofdpagina. Ik kwam er zelf niet uit, dus ik hef het chatgpt gevraagd. Het blijkt dat ik de dataset moest inladen in mijn component en dat ik de component moest aanspreken in mijn hoofdcomponent op deze manier: <Search {data} {updateChart} />. Ik had het eerst op deze manier: <Search />, maar dat is dus niet juist:

<img width="1680" alt="Scherm­afbeelding 2025-02-04 om 10 30 09" src="https://github.com/user-attachments/assets/aea808af-b4f1-4048-bcdd-da7df9335cd3" />

<img width="431" alt="Scherm­afbeelding 2025-02-04 om 10 30 53" src="https://github.com/user-attachments/assets/8a64d4d9-4ddc-4af8-9f96-4176fe38156c" />

De zoekbalk functioneerd nu wel. Ik ga de zelfde stappen volgen voor de andere componenten.




