# score
<img width="1099" height="713" alt="Schermopname (250)" src="https://github.com/user-attachments/assets/d40af10a-a8f0-4d1d-a862-48c8546203d8" />

# passes audits

**Vertraging van documentverzoek**

_Je eerste netwerkverzoek is het belangrijkst. Verminder de vertraging door omleidingen te vermijden, een snelle serverreactie te garanderen en tekstcompressie aan te zetten.FCPLCPZonder score_

### In mijn eigen woorden:

Wanneer je een website opent stuurt je browser eerst een verzoek naar de server om de pagina op te halen. Dit is het allereerste contact tussen de gebruiker en de website. Als dit verzoek langzaam is, duurt het langer voordat de website begint met laden daardoor kan de hele website traag aan voelen.

<br>
<br>

**DOM-grootte optimaliseren**


_Een grote DOM kan de duur van stijlberekeningen en dynamische aanpassingen van de indeling verlengen, wat de responsiviteit van de pagina beïnvloedt. Een grote DOM vergroot ook het geheugengebruik_

### In mijn eigen woorden:

Als een pagina een grote DOM heeft (dus heel veel elementen), kan dit ervoor zorgen dat de website trager wordt. De browser moet dan langer nadenken over hoe alles eruit moet zien (stijlberekeningen) en hoe de elementen op de pagina geplaatst moeten worden (layout). Dit maakt de pagina minder snel en minder soepel in gebruik.

<br>
<br>


**Gedupliceerd JavaScript**

_Verwijder grote, dubbele JavaScript-modules uit bundels, zodat er minder onnodige bytes worden verbruikt door netwerkactiviteit._

### In mijn eigen woorden:
Gedupliceerd JavaScript betekent dat dezelfde code meerdere keren in een website voorkomt. Dit kan gebeuren als verschillende bestanden of modules dezelfde functies bevatten.


<br>
<br>


**Gedwongen dynamische aanpassing**

_Een geforceerde dynamische aanpassing vindt plaats als JavaScript geometrische eigenschappen (zoals offsetWidth) opvraagt nadat stijlen zijn ongeldig gemaakt door een wijziging in de DOM-status. Dit kan leiden tot slechte prestaties. Meer informatie over [gedwongen dynamische aanpassingen](https://developers.google.com/web/fundamentals/performance/rendering/avoid-large-complex-layouts-and-layout-thrashing?utm_source=lighthouse&utm_medium=devtools#avoid-forced-synchronous-layouts) en mogelijke beperkende maatregelen_

### In mijn eigen woorden:

Een geforceerde dynamische aanpassing gebeurt wanneer JavaScript informatie opvraagt over de grootte of positie van een element (zoals breedte of hoogte), terwijl de browser die informatie nog niet heeft bijgewerkt na een verandering op de pagina.



<br>
<br>


**Kijkvenster optimaliseren voor mobiel**
<br>
<br>
_Tikinteracties kunnen [tot 300 ms vertraagd](https://developer.chrome.com/blog/300ms-tap-delay-gone-away/?utm_source=lighthouse&utm_medium=devtools) worden als het kijkvenster niet is geoptimaliseerd voor mobiel._

### In mijn eigen woorden:

Op mobiele apparaten kan er een kleine vertraging zitten tussen het moment dat een gebruiker op het scherm tikt en wanneer de website reageert
Dit gebeurt wanneer een website niet goed is ingesteld voor mobiele apparaten.

<br>
<br>


Verklein de css

Als je css-bestanden verkleint, kun je de omvang van netwerkpayloads verkleinen


### In mijn eigen woorden:
CSS-bestanden bepalen hoe een website eruitziet (zoals kleuren, lettertypes en layout). Als deze bestanden groot zijn, duurt het langer voordat ze zijn gedownload door de browser.

Door CSS-bestanden te verkleinen, wordt de hoeveelheid data (de netwerkpayload) kleiner. Dit betekent dat de browser minder hoeft te downloaden, waardoor de website sneller kan laden.

<br>
<br>

# Failed audits

### Verkort de JavaScript-uitvoeringstijd 

De website gebruikt veel JavaScript, waardoor het verwerken laden, lezen en uitvoeren van deze code ongeveer 1,7 seconden duurt.De browser moet al deze JavaScript eerst verwerken voordat de website goed werkt. Dit kost tijd en zorgt ervoor dat de website traag reageert. Gebruikers merken dit doordat knoppen later reageren of de pagina langzaam voelt


**Oplossingen**

* Minder JavaScript gebruikenVerwijder onnodige of ongebruikte code.
* Bestanden kleiner maken Zorg dat JavaScript-bestanden zo klein mogelijk is.

<br>
<br>

**Primaire threadbewerkingen minimaliseren**

De browser is te lang bezig op de primaire thread. In dit geval duurt dat ongeveer 3,1 seconden. De primaire thread is het deel van de browser dat belangrijke taken uitvoert, zoals het verwerken van JavaScript, het opmaken van de pagina en het reageren op acties van de gebruiker.


**Oplossingen**

* Ongebruikte CSS verwijderen
* Maak afbeeldingen kleiner en gebruik moderne formaten, zodat ze sneller laden en minder werk kosten voor de browser.


<br>
<br>

**Afbeeldingselementen hebben geen expliciete width en height**

De browser weet van tevoren niet hoeveel ruimte hij moet vrijhouden voor de afbeelding. Daardoor wordt de pagina eerst zonder afbeelding weergegeven, en zodra de afbeelding geladen is, verschuift de layout.


**Oplossingen**

* Geef afbeeldingen altijd een vaste width en height mee in de HTML
* Of style het met CSS

<br>
<br>


### Pagina heeft herstel van Back-Forward Cache voorkomen 

De Back-Forward Cache is een techniek in de browser waarbij een pagina tijdelijk wordt opgeslagen wanneer je deze verlaat. Als je daarna op de terugknop of klikt kan de pagina meteen worden getoond zonder opnieuw te laden. 

**Oplossingen**

* Zorg ervoor dat de WebSocket-verbinding automatisch wordt afgesloten zodra de gebruiker de pagina verlaat.

## desktop
<img width="1033" height="489" alt="Schermopname (251)" src="https://github.com/user-attachments/assets/398c8b74-2182-4982-8cf4-8b10ce31a357" />

de grote verschillen tussen desktop en mobiel

****1. Langere laadtijden op mobiel****

Op mobiel duurt het laden vaak langer dan op desktop.

****2. Meer problemen met de primaire thread****

In de mobile test zie je vaak dat de primaire thread zwaarder belast wordt.

****3. Afbeeldingen zorgen op mobiel sneller voor problemen****


 # PageSpeed Insights



<img width="1221" height="814" alt="Schermopname (252)" src="https://github.com/user-attachments/assets/d1f33c16-5221-42b4-9c81-cf7bcb3fff6c" />

<img width="1234" height="783" alt="Schermopname (254)" src="https://github.com/user-attachments/assets/343f202d-2342-478d-91d0-c823172d612c" />

