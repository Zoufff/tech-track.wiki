# Designrationale

pdf:

[DR-SoufianeAyaou.pdf](https://github.com/user-attachments/files/17952187/DR-SoufianeAyaou.pdf)




In tekst-formaat:

## 1. Onderzoeksvraag

Ik ondervond een CORS-fout bij het gebruik van de Fetch API om data op te halen van de externe API `https://ghoapi.azureedge.net`. De foutmelding gaf aan dat de browser de request blokkeerde omdat de API geen `Access-Control-Allow-Origin` header stuurde. Mijn vraag was: **Hoe kan ik dit CORS-probleem oplossen?**

## 2. Methode

In eerste instantie gebruikte ik een browser-plugin om de CORS-beperkingen te omzeilen. Deze oplossing werkte tijdelijk, maar het probleem bleef bestaan op de live omgeving. Daarom besloot ik een proxy server te gebruiken als oplossing voor het CORS-probleem.

### Oplossingen onderzocht:
1. **Browser-plugin**:
   - De plugin voegde de CORS-headers toe en maakte verzoeken mogelijk, maar werkte alleen lokaal en niet op de live website.
   
2. **Proxy server**:
   - Door een **proxy server** tussen mijn frontend en de externe API te plaatsen, omzeilde ik de CORS-beperkingen. De server maakt het mogelijk om data op te halen zonder dat de browser de request blokkeert.

### Opzet van de proxy server:
- Ik zette een **Node.js** server op met **Express** en gebruikte **axios** om de externe API aan te roepen. De server stuurt de data door naar de frontend, waardoor de CORS-beperkingen niet van toepassing zijn.

Het opzetten van de proxy server zorgde ervoor dat de data op zowel localhost als de live versie op Vercel correct geladen werd. Dit biedt een praktische oplossing voor CORS-problemen die vaak voorkomen bij het werken met externe APIs.

toelichting code: 

```
import express from 'express';
import axios from 'axios';
import cors from 'cors'; // Importeert CORS-middleware

const app = express();
const port = 3000;

// CORS-middleware toevoegen
app.use(cors());

app.get('/proxy', async (req, res) => {
  try {
    // De externe API URL
    const apiUrl = 'https://ghoapi.azureedge.net/api/WHOSIS_000001';
    
    // Haalt de gegevens op van de externe API
    const response = await axios.get(apiUrl);

    // Stuurt de data terug naar de front-end
    res.json(response.data);
  } catch (error) {
    console.error('Fout bij het ophalen van data:', error);
    res.status(500).send('Er is een fout opgetreden bij het ophalen van de data.');
  }
});

app.listen(port, () => {
  console.log(`Proxy server draait op http://localhost:${port}`);
});
```

- Met de variable const app = express() maak een nieuwe express server aan.
- app.use(cors()): Deze regel zorgt ervoor dat de server verzoeken van alle domeinen (cross-origin) accepteert door CORS in te schakelen. 
- app.get('/proxy', async (req, res)): Dit definieert een route /proxy die, wanneer aangeroepen, de data van de externe WHO API ophaalt en de response terugstuurt.
- axios.get(apiUrl): Hier wordt een GET-verzoek gestuurd naar de WHO API om de levensverwachtingsdata op te halen.
- res.json(response.data): Als het verzoek succesvol is, wordt de data die ik van de API ontvangen heb in JSON-formaat teruggestuurd naar de frontend.

## 4. Conclusie

De proxy server oplossing was succesvol. Het stelde me in staat om CORS-beperkingen te omzeilen en data van de externe API op te halen zonder blokkades, zowel lokaal als op Vercel. Deze aanpak biedt een robuuste manier om CORS-problemen in toekomstige projecten aan te pakken.
