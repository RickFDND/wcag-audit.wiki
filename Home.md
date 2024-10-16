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
5. toegankelijkheidsprobleem waarbij de koppen (h1, h2, h3, etc.) op een webpagina niet in de juiste hiërarchische volgorde worden gebruikt. Dit kan verwarrend zijn voor gebruikers, vooral voor degenen die assistieve technologieën zoals schermlezers gebruiken om door de inhoud van de pagina te navigeren.

Oplossing:
1. <alt> bij je images toevoegen.
2. bijvoorbeeld <alt> element of <aria-label>
3. dit is op te lossen met background-color of gewoon color in CSS. 
4. een <lang=nl> toevoegen.
5. h1 h2 h3 gebruiken in plaats van alles <p> of zonder element.
</p>

<p>
Handmatige test:
Keyboard: je kan met het keyboard goed overweg op de website de tabindex is juist gebruikt via de DOM order.

Screenreader: 
De website bevat alle vereiste toegankelijkheidselementen:

Alle afbeeldingen hebben correcte alt-tekst, met uitzondering van presentatieve afbeeldingen die een lege alt-waarde hebben (alt="").
Alle bedieningselementen zijn voorzien van een label, inclusief aangepaste bedieningselementen met aria-label of aria-labelledby.
Aangepaste bedieningselementen hebben een geschikte rol en noodzakelijke ARIA-attributen, zoals role="checkbox" en aria-checked voor een aangepaste checkbox.
De informatie op de pagina volgt een logische volgorde in de DOM, zodat schermlezers de content correct aankondigen.
Alle inhoud is toegankelijk voor schermlezers, tenzij expliciet verborgen met aria-hidden="true" wanneer nodig.

interactive elements en headings and landmarks:

De website bevat alle interactieve elementen en juiste koppen en landmarks:

Interactieve elementen zoals knoppen, links en formulieren zijn correct gelabeld en toegankelijk.
Koppen (H1-H6) en landmarks zoals <header>, <nav>, <main>, en <footer> zijn goed gestructureerd voor navigatie met schermlezers.








