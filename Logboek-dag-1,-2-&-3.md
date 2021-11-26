## Maandag 22-11

Vandaag hebben wij een kleine uitleg over de basis van REACT en beginnen wij met het aanmaken van onze eigen REACT app. Aangezien ik nog geen ervaring heb met REACT vind ik de uitleg best lastig om allemaal te volgen. Ook wordt mij niet helemaal duidelijk wat nou precies de opdracht is voor het werken met REACT en wat dus verwacht wordt om te maken. Ik besluit in ieder geval mijn REACT app aan te maken door de volgende regel in mijn Terminal toe te voegen: `npx create-react-app <naam van je folder>`. Vervolgens zag ik dat allemaal bestanden aangemaakt werden in mijn folder en kreeg ik het voorbeeld in mijn _localhost_ terug. Verder had ik dus geen idee wat ik moest doen en bleef ik hier dus hangen.

## Dinsdag 23-11

Aangezien ik gister nog niet echt een echte start heb gemaakt aan het werken aan mijn project, is vandaag het moment hiervoor. Ik ga proberen om mijn data op te halen in mijn REACT app. Hiervoor behoud ik mijn fetch die ik al eerder heb gebruikt om ook hierbij de data uit mijn API te halen. Vervolgens voeg ik al mijn eerder gemaakte filters hieraan toe om zo naast het binnenhalen van de data, ook meteen de data op te schonen. Dit heb ik voor nu allemaal in één aparte module samengevoegd.

```js
const countriesList = require('countries-list');
const countries = Object.values(countriesList.countries);

function getData() {
    return new Promise((resolve) => {
        fetch('https://exchangerate-api.p.rapidapi.com/rapid/latest/EUR', {
            'method': 'GET',
            'headers': {
                'x-rapidapi-host': 'exchangerate-api.p.rapidapi.com',
                'x-rapidapi-key': 'd049923f05mshe1a2ad3cc776bebp102006jsnd2a7bbcc040d'
            }
        })
            .then(res => res.json())
            .then(data => cleanUpData(data))

        // Sort API per continent
        function filterContinents(data, continent) {
            return Object.keys(data.rates).map(key => {
                if (continent.has(key) && key !== 'EUR') {
                    return { currency: key, value: data.rates[key] };
                }
            });
        }

        function cleanUpData(data) {
            // Sort NPM package per continent
            function sortCurrencies(continent) {
                return countries
                    .filter(country => country.continent === continent)
                    .map(country => country.currency.split(',').shift())
                    .reduce((j, k) => j.add(k), new Set());
            }

            // Split NPM package into separate variables
            const europeanCurrencies = sortCurrencies('EU');
            const southAmericanCurrencies = sortCurrencies('SA');
            const northAmericanCurrencies = sortCurrencies('NA');
            const africanCurrencies = sortCurrencies('AF');
            const asianCurrencies = sortCurrencies('AS');
            const oceanianCurrencies = sortCurrencies('OC');

            // Return data from API per continent (without undefined)
            // return {
            //     'EU': filterContinents(data, europeanCurrencies).filter(d => !!d),
            //     'SA': filterContinents(data, southAmericanCurrencies).filter(d => !!d),
            //     'NA': filterContinents(data, northAmericanCurrencies).filter(d => !!d),
            //     'AF': filterContinents(data, africanCurrencies).filter(d => !!d),
            //     'AS': filterContinents(data, asianCurrencies).filter(d => !!d),
            //     'OC': filterContinents(data, oceanianCurrencies).filter(d => !!d)
            // }

            resolve({
                'EU': filterContinents(data, europeanCurrencies).filter(d => !!d),
                'SA': filterContinents(data, southAmericanCurrencies).filter(d => !!d),
                'NA': filterContinents(data, northAmericanCurrencies).filter(d => !!d),
                'AF': filterContinents(data, africanCurrencies).filter(d => !!d),
                'AS': filterContinents(data, asianCurrencies).filter(d => !!d),
                'OC': filterContinents(data, oceanianCurrencies).filter(d => !!d)
            })
        }
    })
}

export default getData;
```

Om vervolgens de data in mijn App.js te kunnen gebruiken ben ik aan de gang gegaan met wat React hooks, namelijk _useState_ en _useEffect_. Hiermee probeer ik de data die ik in mijn aparte module heb gefilterd, op te halen in mijn component en deze aan een nieuwe variabele mee te geven. In dit geval heb ik ervoor gekozen om deze variabele _json_ te noemen.

```js
const [json, setJson] = useState(null);
useEffect(() => {
  getData().then(data => setJson(data))
})
```

## Woensdag 24-11

Nu ik de data allemaal heb verzameld, is het de bedoeling om ook daadwerkelijk een visualisatie hiervan te gaan maken. We krijgen een voorbeeld waarin een barchart wordt gemaakt van Angelo en ik besluit dit als eerste over te nemen in mijn code editor. Vervolgens probeer ik de data die Angelo heeft gebruikt, om te zetten naar mijn eigen data door benamingen aan te passen. Tot slot maak ik de barchart aan in mijn App.js en geef ik de eerder opgehaalde data hieraan mee.

#### useD3 code
```js
import React from 'react';
import * as d3 from 'd3';

const useD3 = (renderChartFn, dependencies) => {
    const ref = React.useRef();

    React.useEffect(() => {
        renderChartFn(d3.select(ref.current));
        return () => { };
    }, dependencies);
    return ref;
};

export default useD3;

```

#### BarChart code
```js
import useD3 from "../hooks/useD3";
import React from "react";
import * as d3 from "d3";
function BarChart({ data }) {
    const ref = useD3(
        (svg) => {
            const height = 500;
            const width = 500;
            const margin = { top: 20, right: 30, bottom: 30, left: 40 };
            const margin = { top: 40, right: 20, bottom: 20, left: 120 };
            const height = 750 - margin.top - margin.bottom;
            const width = 1500 - margin.left - margin.right;

            const x = d3
                .scaleBand()
                .domain(data.map((d) => d.currency))
                .rangeRound([margin.left, width - margin.right])
                .padding(0.1);
            const y1 = d3
                .scaleLinear()
                .domain([0, d3.max(data, (d) => d.value)])
                .rangeRound([height - margin.bottom, margin.top]);

            const xAxis = (g) =>
                g.attr("transform", `translate(0,${height - margin.bottom})`).call(
                    d3
                        .axisBottom(x)
                        .tickValues(
                            d3
                                .ticks(...d3.extent(x.domain()), width / 40)
                                .filter((v) => x(v) !== undefined)
                        )
                        .tickSizeOuter(0)
                );
                g
                    .attr("transform", `translate(0,${height - margin.bottom})`)
                    .style("color", "#61dafb")
                    .call(d3.axisBottom()
                        .scale(x));

            const y1Axis = (g) =>
                g
                    .attr("transform", `translate(${margin.left},0)`)
                    .style("color", "#440099")
                    .call(d3.axisLeft(y1).ticks(null, "s"))
                    .call((g) => g.select(".domain").remove())
                    .call((g) =>
                        g
                            .append("text")
                            .attr("x", -margin.left)
                            .attr("y", 10)
                            .attr("fill", "currentColor")
                            .attr("text-anchor", "start")
                            .text(data.y1)
                    );
                    .style("color", "#61dafb")
                    .call(d3.axisLeft()
                        .scale(y1));

            svg.select(".x-axis").call(xAxis);
            svg.select(".y-axis").call(y1Axis);

            svg
                .select(".plot-area")
                .attr("fill", "#6b09df")
                .attr("fill", "#61dafb")
                .selectAll(".bar")
                .data(data)
                .join("rect")
                .attr("class", "bar")
                .attr("x", (d) => x(d.currency))
                .attr("width", x.bandwidth())
                .attr("y", (d) => y1(d.value))
                .attr("height", (d) => y1(0) - y1(d.value));
        },
        [data.length]
    );
    return (
        <svg
            ref={ref}
            style={{
                height: 500,
                height: 750,
                width: "100%",
                marginRight: "0px",
                marginLeft: "0px"
            }}
        >
            <g className="plot-area" />
            <g className="x-axis" />
            <g className="y-axis" />
        </svg>
    );
}
export default BarChart;
```

#### App code
```js
{json?.EU && <BarChart data={json.EU} />}
```