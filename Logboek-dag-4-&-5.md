## Donderdag 25-11

Gister was het gelukt om een barchart te maken met de voorbeeldcode van Angelo, maar vandaag wil ik deze code proberen om te zetten naar mijn code die ik voor de voorgaande vakken heb gebruikt. Tot mijn verbazing gaat dit relatief gemakkelijk en kan ik door veel dingen aan te passen opnieuw een barchart in mijn browser krijgen. Deze barchart is nu vrijwel hetzelfde als de barchart die ik op het einde van Frontend-Data had.

```js
import useD3 from '../hooks/useD3';
import React, { useEffect, useState } from 'react'
import * as d3 from 'd3';

function BarChart({ data, selectedFilter }) {
    const margin = { top: 40, right: 20, bottom: 20, left: 120 };
    const height = 750 - margin.top - margin.bottom;
    const width = 1500 - margin.left - margin.right;

    const ref = useD3(
        (svg) => {
            const xScale = d3
                .scaleLinear()
                .domain([0, d3.max(data, (d) => d.value)])
                .range([0, width]);
            const yScale = d3
                .scaleBand()
                .domain(data.map((d) => d.currency))
                .rangeRound([0, height])
                .paddingInner(0.15);

            const xAxis = d3.axisTop().scale(xScale);
            const yAxis = d3.axisLeft().scale(yScale);

            const g = svg
                .select('g')
                .attr('transform', `translate(${margin.left},${margin.top})`)
                .attr('class', 'chart')

            const g_xAxis = g.append('g').attr('class', 'x-axis')
            const g_yAxis = g.append('g').attr('class', 'y-axis')

            const rect = svg
                .select('.chart')
                .selectAll('rect')
                .data(data, d => d.name)
                .join(enter => {
                    const rect_enter = enter.append('rect').attr('x', 0)
                    rect_enter.append('title')
                    return rect_enter
                })

            rect
                .attr('height', yScale.bandwidth())
                .attr('y', (d) => yScale(d.currency))
                .transition()
                .attr('width', (d) => xScale(d.value))
                .duration(1500)
                .ease(d3.easeCircleOut);

            rect.select('title')
                .text((d) => d.currency);

            svg.select('.x-axis').call(xAxis);
            svg.select('.y-axis').call(yAxis);
        },
        [data.length, selectedFilter]
    );

    return (
        <svg
            ref={ref}
            style={{
                height: 750,
                width: '100%',
                marginRight: '0px',
                marginLeft: '0px'
            }}
        >
            <g className='plot-area' />
            <g className='x-axis' />
            <g className='y-axis' />
        </svg >
    );
}

export default BarChart;
```

Aangezien ik nu al bezig ben met het gelijk trekken van mijn nieuwe barchart met diegene van het vorige vak, besluit ik om ook de styling gelijk te trekken. Hiervoor zorg ik eerst dat de tekst op dezelfde lijn staat als de grafiek. Vervolgens ga ik met de kleuren aan de gang door dezelfde achtergrondkleur te geven aan de body. Tot slot geef ik de balken in de grafiek ook dezelfde kleur en voeg ik hier de eerdere hover state aan toe.

```css
.App-header {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  color: black;

  p {
    font-style: italic;
    margin: 0 auto;
  }

  h1, p, form {
    margin-left: 120px;
  }

  label {
    margin-left: 1em;

    &:first-of-type {
      margin-left: 0;

      input {
        margin-left: 0;
      }
    }
  }

  rect {
    fill: indigo;
    fill-opacity: 0.7;
  
    &:hover {
      fill-opacity: 1;
    }
  }
}
```

## Vrijdag 26-11

Aangezien ik door alle hectiek in de afgelopen dagen geen tijd heb gehad voor mijn Wiki, besluit ik mij vandaag eerst hierop te focussen. Ik schrijf de logboeken van de afgelopen dagen en zoek de code in mijn commits terug die ik op die dagen heb gemaakt. Ik merk dat het toch ietwat onhandig is om je logboek achteraf te schrijven, aangezien je je code dan al meerdere keren overschreven hebt. Dit wil ik toch in het vervolg gewoon op de dag zelf proberen bij te houden.

Nadat mijn Wiki was bijgewerkt, kon ik weer verder met het verbeteren van mijn code. Ik probeer als allereerst om mijn code in het component _BarChart_ op te splitsen in verschillende modules. Ik merk alleen al gauw dat ik dan veel foutmeldingen krijg, zoals het niet kunnen gebruiken van hooks buiten een React component, etc. Ik besluit dit voor nu achterwege te laten en aan de slag te gaan met een _Tooltip_. Ik vind een package genaamd _react-tooltip_ waarmee je makkelijk een tooltip kan toevoegen. Ik probeer dit uit, maar krijg dit telkens maar niet aan de praat. Zelfs na het doorzoeken van verschillende documentaties, lukt het mij niet om hier verder mee te komen. Vandaar dat ik besluit om de manier te gebruiken die ik bij het vorige vak ook heb gebruikt en dit werkt vrij snel.

#### BarChart code
```js
function onMouseMove(d, data) {
    const xPosition = d.clientX;
    const yPosition = d.clientY;

    d3.select('#tooltip')
        .classed('hidden', false)
        .style('left', xPosition + -40 + 'px')
        .style('top', yPosition + -40 + 'px')

    d3.select('#content')
        .classed('hidden', false)
        .text(`${data.currency}: ${data.value}`)
}

function onMouseOut() {
    d3.select('#tooltip').classed('hidden', true)
    d3.select('#content').classed('hidden', true)
}

rect
    .on('mousemove', onMouseMove)
    .on('mouseout', onMouseOut)
```

#### App code
```js
<div className='hidden' id='tooltip'>
  <p className='hidden' id='content'></p>
</div>
```

Nadat ik mijn Tooltip werkend heb gekregen, ga ik verder met het toevoegen van mijn filters. Hiervoor kan ik mijn code in het component _BarChart_ gelijk houden. De aanpassingen zullen plaatsvinden in het component _App_ en ik begin met het toevoegen van mijn filter buttons. Vervolgens heb ik, met behulp van het voorbeeld van een medestudent, ervoor gezorgd dat de buttons een waarde aan een variabele geven wanneer deze aangevinkt worden met een _onChange_ functie. Tot slot geef ik de waarde in de eerder genoemde variabele mee aan mijn data voor het _BarChart_ component om de juiste array te gebruiken.

```js
const [selectedFilter, setselectedFilter] = useState('EU')
function onRadioButtonChange(e) {
  setselectedFilter(e.currentTarget.value)
}

<form>
  <label><input type='radio' name='filter' value='EU' id='filter' checked={selectedFilter === 'EU'} onChange={onRadioButtonChange} />Europe</label>
  <label><input type='radio' name='filter' value='NA' id='filter' checked={selectedFilter === 'NA'} onChange={onRadioButtonChange} />North America</label>
  <label><input type='radio' name='filter' value='SA' id='filter' checked={selectedFilter === 'SA'} onChange={onRadioButtonChange} />South America</label>
  <label><input type='radio' name='filter' value='AF' id='filter' checked={selectedFilter === 'AF'} onChange={onRadioButtonChange} />Africa</label>
  <label><input type='radio' name='filter' value='AS' id='filter' checked={selectedFilter === 'AS'} onChange={onRadioButtonChange} />Asia</label>
  <label><input type='radio' name='filter' value='OC' id='filter' checked={selectedFilter === 'OC'} onChange={onRadioButtonChange} />Oceania</label>

{json?.EU && <BarChart data={json[selectedFilter]} />}
```
