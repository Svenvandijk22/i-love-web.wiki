# score
<img width="1099" height="713" alt="Schermopname (250)" src="https://github.com/user-attachments/assets/d40af10a-a8f0-4d1d-a862-48c8546203d8" />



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


**Gedwongen dynamische aanpassing**
<br>
<br>
_Een geforceerde dynamische aanpassing vindt plaats als JavaScript geometrische eigenschappen (zoals offsetWidth) opvraagt nadat stijlen zijn ongeldig gemaakt door een wijziging in de DOM-status. Dit kan leiden tot slechte prestaties. Meer informatie over [gedwongen dynamische aanpassingen](https://developers.google.com/web/fundamentals/performance/rendering/avoid-large-complex-layouts-and-layout-thrashing?utm_source=lighthouse&utm_medium=devtools#avoid-forced-synchronous-layouts) en mogelijke beperkende maatregelen_


**Kijkvenster optimaliseren voor mobiel**
<br>
<br>
_Tikinteracties kunnen [tot 300 ms vertraagd](https://developer.chrome.com/blog/300ms-tap-delay-gone-away/?utm_source=lighthouse&utm_medium=devtools) worden als het kijkvenster niet is geoptimaliseerd voor mobiel._


Verklein de css
<br>
<br>
Als je css-bestanden verkleint, kun je de omvang van netwerkpayloads verkleinen



