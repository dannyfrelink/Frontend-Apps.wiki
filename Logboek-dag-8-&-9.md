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

Blur toevoegen, poging tot wereldkaart disabelen, README schrijven, Code comments toevoegen, tekst toevoegen die zegt dat dit te hoogste values zijn (barchart) & deployen