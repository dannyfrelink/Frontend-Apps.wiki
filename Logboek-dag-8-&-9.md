## Woensdag 01-12

Aangezien ik gister mijn grafiek kleiner heb gekregen, kan ik vandaag verder met het stylen van mijn overlay. Het doel is namelijk om ervoor te zorgen dat de barchart in het midden van je scherm tevoorschijn komt wanneer er is geklikt op een continent. Hiervoor gebruik ik om het makkelijk te houden _transform: translate()_ in CSS en bepaal zo het midden van het scherm. Ik probeer dit responsive te doen door _vw_ te gebruiken, maar ik kom erachter dat mijn barchart niet responsive is en het lukt mij niet om dat te fixen. Ik kan namelijk geen mogelijkheid vinden om in JS gebruik te maken van _vw_ in plaats van _px_. Ik geef ook nog een witte achtergrond mee om het daadwerkelijk een overlay te maken.

```css
.barchart {
  transform: translate(28vw, 180px);
  background-color: white;

  .chart {
    transform: translate(40px, 40px);
  }
}
```

Ik wil er ook voor zorgen dat je niet iedere keer de pagina hoeft te refreshen om ervoor te zorgen dat de barchart weer uit je scherm verdwijnt. Ik besluit hiervoor een simpele close button toe te voegen aan mijn overlay. Deze link ik terug naar de homepagina, zodat de overlay weer uit je scherm verdwijnt. 

```js
// In de onClick functie (WorldMap component)
d3.select('.close').style('display', 'block');

// Toevoegen link voor close button (App component)
<a href="/" class="close"></a>
```

```css
.close {
  position: absolute;
  right: 28vw;
  top: 185px;
  width: 32px;
  height: 32px;
  z-index: 1;
  opacity: 0.5;
  display: none;
}
.close:hover {
  opacity: 1;
}
.close:before, .close:after {
  position: absolute;
  left: 15px;
  content: ' ';
  height: 33px;
  width: 2px;
  background-color: black;
}
.close:before {
  transform: rotate(45deg);
}
.close:after {
  transform: rotate(-45deg);
}
```

Vervolgens besloot ik dat ik ook nog een tooltip wilde toevoegen aan mijn wereldkaart. Hierin leek het mij leuk om te vermelden wat de gemiddelde waarde van de valuta's is in dat continent. Helaas kon ik niet simpelweg de hover states van de barchart hiervoor hergebruiken, maar moest ik de _onMouseMove_ iets aanpassen. De _onMouseLeave_ kon verder gewoon hergebruikt worden. Ik moet namelijk nu in de hover functie de juiste dataset selecteren, terwijl ik die bij de barchart al vanaf het component _App_ kon meegeven. Ook maak ik een simpele variabele aan die het gemiddelde berekend (heb ik eerder ook al geschreven).

```js
function onMouseMove(d) {
    const continentId = d.currentTarget.dataset.continent;
    const dataSet = data[continentId];

    const xPosition = d.clientX;
    const yPosition = d.clientY;

    d3.select('#tooltip')
        .classed('hidden', false)
        .style('left', xPosition + -90 + 'px')
        .style('top', yPosition + -40 + 'px');

    const values = dataSet.map(d => d.value);
    const average = Math.round(values.reduce((a, b) => a + b, 0) / (values.length));

    d3.select('#content')
        .classed('hidden', false)
        .text(`Average value of currency: ${average}`);
}
```

## Donderdag 02-12

Vandaag begin ik met het schrijven van documentatie. Zo heb ik nog geen README geschreven voor mijn repository en besluit ik dus om dit eerst te doen. Ik gebruik hiervoor dezelfde layout als mijn vorige repo's en pas ik het concept en de wishlist aan. Vervolgens ga ik ook nog wat verder werken aan mijn Wiki. Zo zorg ik nog voor een bruikbare sidebar en zorg ik dat mijn bronnen APA geschreven zijn. Ook voeg ik nog een [evaluatie](https://github.com/dannyfrelink/Frontend-Apps/wiki/Evaluatie) toe aan mijn Wiki over hoe ik het de afgelopen weken zelf vond gaan.

Vervolgens ga ik ook nog even wat kleine dingen aanpassen aan mijn code. Zo zorg ik nog voor wat extra code comments om mijn code wat leesbaarder te maken. Verder wil ik ook nog wat kleine dingen aan styling doen. Zo wil ik als je de overlay met barchart in het scherm hebt staan, ervoor zorgen dat de wereldkaart niet klikbaar is. Ik probeer ook de focus op de overlay te leggen door een _blur filter_ aan de wereldkaart toe te voegen. Dit heb ik allebei gedaan door onderstaande code in mijn eerder geschreven _onClick_ functie te schrijven.

```js
d3.select('.worldmap')
    .style('filter', 'blur(5px)')
    .style('pointer-events', 'none');
```

Ik merk dat mijn overlay nog wat problemen ervaart op verschillende formaten, aangezien deze niet responsive is gemaakt. Ik besluit te gaan zoeken naar een manier hoe ik ervoor kan zorgen dat mijn SVG kleiner schaalt wanneer ik op een kleiner scherm mijn website laad. Ik had dit eerder al geprobeerd met _viewBox_, maar dit werkte niet zoals ik wilde. Deze keer kom ik wederom deze manier tegen, maar ik zie dat dit ook vaak gecombineerd wordt met de attribute _preserveAspectRatio_. Ik besluit het uit te proberen en tot mijn verbazing werkt dit direct.

```js
        <svg
            viewBox="0 0 750 375"
            preserveAspectRatio="xMidYMid meet"
        >
```

Aangezien ik in mijn overlay voor nu alleen een barchart toon, zegt dit nog niet zoveel aan een buitenstaander. Vandaar dat ik nog een tekstje wilde toevoegen waarin ik aangeef dat dit de valuta's zijn met de hoogste waardes in het gekozen continent. Hiervoor moest ik mijn code wel iets omgooien, maar uiteindelijk maakte dit mijn oude code alleen maar netter. Ik geef de _<div>_ van zichzelf `display: none;` mee als styling en in de _onClick_ functie zet ik deze terug op `display: block;`

#### App component
```js
<div className='barchart'>
  {/* Creates anchor for close button overlay */}
  <a href='/' class='close'></a>

  {/* Title in the overlay */}
  <h2>Currencies with the highest value in {currentId} </h2>

  {/* Shows BarChart if json and currentId is loaded */}
  {json && currentId ? <BarChart data={json[currentId]} /> : null}
</div>
```

Tot slot is onderdeel van de beoordeling om jouw gemaakte applicatie online te deployen. Dit heb ik ook al eerder in Blok Tech gedaan en heb hier destijds Heroku voor gebruikt. Ik kan me herinneren dat dit toen vrij moeizaam ging, aangezien het geheel toen ook gelinkt moest zijn aan een database. Nu is dit echter makkelijk en in het voorbeeld van Vincent zag ik hoe makkelijk Vercel te gebruiken was. Ik besloot dit ook te gebruiken en probeerde het te deployen. Ik liep wel tegen een kleine error aan, maar met een klein beetje hulp van Google kon ik een oplossing vinden. Na niet lang vastlopen is het uiteindelijk gelukt om [mijn applicatie](https://frontend-apps-lovat.vercel.app/) succesvol te deployen.

