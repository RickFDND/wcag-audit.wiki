Kleine sluis website lighthouse test.
<img src=https://github.com/user-attachments/assets/31d83492-d5ed-4602-9e97-d3d40a3c605d>

<p>
Problemen:
1. Image elements do not have [alt] attributes
2. Links do not have a discernible name
3. Background and foreground colors do not have a sufficient contrast ratio
4. <html> element does not have a [lang] attribute
5. Heading elements are not in a sequentially-descending order

Betekenis:
1. De elementen hebben geen alt dus geen text bij de image. Dat is dan niet te lezen voor mensen die afhankelijk zijn van screenreaders.
2. Het betekent dat de links op een pagina niet op een duidelijke manier zijn gelabeld, waardoor ze moeilijk te begrijpen of te gebruiken zijn voor mensen met een beperking, zoals blinden of slechtzienden, die afhankelijk zijn van schermlezers.
3. Het betekent dat de kleuren van de voorgrond (zoals tekst) en de achtergrond niet voldoende contrast hebben, waardoor de inhoud moeilijk leesbaar kan zijn voor sommige gebruikers, vooral voor mensen met visuele beperkingen zoals kleurenblindheid of slechtziendheid.
4. betekent dat het <html>-element van een webpagina geen lang-attribuut bevat. Het lang-attribuut geeft de taal van de inhoud van de webpagina aan, wat belangrijk is voor toegankelijkheid en SEO
5. toegankelijkheidsprobleem waarbij de koppen (<h1>, <h2>, <h3>, etc.) op een webpagina niet in de juiste hiërarchische volgorde worden gebruikt. Dit kan verwarrend zijn voor gebruikers, vooral voor degenen die assistieve technologieën zoals schermlezers gebruiken om door de inhoud van de pagina te navigeren.

Oplossing:
1. <alt> bij je images toevoegen.
2. bijvoorbeeld <alt> element of <aria-label>
3. dit is op te lossen met background-color of gewoon color in CSS. 
4. een <lang=nl> toevoegen.
5. <h1> <h2> <h3> gebruiken in plaats van alles <p> of zonder element.
</p>

<p>
Handmatige test:









