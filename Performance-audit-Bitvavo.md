# Audit

Gekozen website: [Bitvavo](https://account.bitvavo.com/markets/XRP-EUR) <br>
Bitvavo is een Nederlandse exchange voor digitale valuta.

## PageSpeed Insights
Resultaten PageSpeed Insights: [Resultaten](https://pagespeed.web.dev/analysis/https-account-bitvavo-com-markets-XRP-EUR/q7ydfrp37x?form_factor=desktop)

De test geeft aan dat er verbetering mogelijk is binnen de LCP categorie. CLS en FCP scoren voldoende en de TBT bedraagt 390ms. Ook is de Speed Index voldoende met 1,2s.

## Metrics

### Largest Contentful Paint (LCP)
LCP meet hoe lang het duurt totdat het grootste content element binnen de viewport is geladen. Om een goede score te halen moet de LCP **2.5** seconden of minder zijn. Tijdens het meten van LCP wordt er gekeken naar `<img>` elementen, `<image>` elementen binnen een `svg` element, `<video>` elementen, elementen met een background image en block-level elementen met text nodes.

Voor het verbeteren van LCP moet er gekeken worden naar het HTML document en de LCP resource. Je wilt dat de LCP resource zo vroeg mogelijk begint met laden en je wilt dat het LCP element zo snel mogelijk rendered. 

* Laadtijd van afbeeldingen/video's verbeteren
  * Zorg ervoor dat traag ladende elementen zo klein mogelijk zijn in bestandsgrootte.
  * Zorg dat afbeeldingen in het juiste formaat zijn opgeslagen en dat ze responsive zijn.
  * Comprimeer afbeeldingen.

* Serverreactietijd verminderen
  * Zorg voor een snelle, goed geoptimaliseerde hosting.

* JavaScript en CSS requests optimaliseren
  * Gebruik inline CSS waar mogelijk.
  * Verkleinen (minifying) van CSS en JavaScript.

***

### Cumulative Layout Shift (CLS)
CLS meet het grootste aantal layout shifts dat tegelijkertijd plaatsvindt. Een layout shift vindt plaats als de positie van een element tussen rendered frames onverwacht veranderd. Deze layout shifts vinden vlak na elkaar plaats met een pauze van 0 tot 5 seconden. De ClS score wordt berekend door de score van de verschillende layout shifts bij elkaar op te tellen. 

Iedere layout shift-score wordt berekend met de volgende formule: **Impact fraction x Distance fraction**. 
Impact fraction is het percentage van de viewport dat in beslag wordt genomen door de layout shift. 
Distance fraction is het percentage van de afstand binnen de viewport die het verschuivende deel afgelegd heeft.

Voor het verbeteren van CLS:

* Afbeeldingen met dimensies
  * Gebruik altijd een `<width>` en `<height>` attribuut op image en video elementen.

* Ads, embeds en iframes zonder dimensies
  * Reserveer ruimte voor ads, embeds en iframes door het gebruik van dimensies. Reserveer hierbij de grootst mogelijke ruimte.
  * Voorkom het inklappen van gereserveerde ruimte als een ad niet laadt.
  * Voorkom het plaatsen van nieuwe content boven bestaande content.

***

### First Contentful Paint (FCP)
FCP meet hoe lang het duurt voordat er content op het scherm wordt weergegeven. Met content wordt hier tekst, afbeeldingen, `<svg>` elementen of `<canvas>` elementen bedoeld.

Voor het verbeteren van FCP:

* Vermijd blokkerende elementen
  * Plaats nooit zomaar JavaScript bestanden, CSS bestanden of fonts van externe bronnen in de head van jouw webpagina. Gebruik bronnen die op jouw eigen domein staan en stel het laden van niet essentiele bronnen zo veel mogelijk uit.
  * Maak gebruik van defer of async zodat scripts het laden van de pagina niet blokkeren.

* Minify CSS
  * Zorg dat dubbele code in CSS zo veel mogelijk wordt verwijderd.

* Verwijder ongebruikte CSS en JavaScript

***

### Speed Index (SI)
De speed index meet hoe snel content visueel wordt weergegeven tijdens het laden van een pagina. Er wordt hierbij gekeken naar de aparte frames tijdens het laden.

Voor het verbeteren van SI:

* Minimaliseer main-thread workload
  * Verminder de complexiteit van css scopes. Gebruik classes als selectors in plaats van selectors die gevormd zijn uit verschillende elementen.
  * Minify CSS en JavaScript.
  * Verwijder ongebruikte JavaScript code.

***

### Total Blocking Time (TBT)
TBT meet hoe lang het duurt totdat user input kan worden verwerkt op een pagina. Hieronder valt, klikken met de muis, tikken op scherm of keyboard gebruik. TBT is de som van alle perioden tussen de FCP en 'Time to Interactive'. Hier wordt rekening gehouden met taken die langer duren dan 50ms.

Voor het verbeteren van TBT:

* Gebruik zo min mogelijk JavaScript.
* Gebruik zo min mogelijk externe scripts.
* Verwijder niet gebruikte Fonts.

## Opportunities

* Beperk niet-gebruikt JavaScript. 
  * Beperk niet-gebruikt JavaScript en stel het laden van scripts uit totdat ze nodig zijn zodat er minder bytes worden verbruikt door netwerkactiviteit.

* Verwijder bronnen die de weergave blokkeren
  * Bronnen blokkeren de eerste weergave voor de pagina. Overweeg kritieke JS/css inline te leveren en alle niet-kritieke JS/stijlen uit te stellen.

## Diagnostics

* Gebruikt geen passieve listeners om scrollprestaties te verbeteren.
  * Overweeg je touch- en event-listeners te markeren als passive om de scrollprestaties van je pagina te verbeteren.

* Lever statische items met een efficiënt cachebeleid
  * Een lange levensduur voor het cachegeheugen kan herhaalde bezoeken aan je pagina versnellen.
