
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

