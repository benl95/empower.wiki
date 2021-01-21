To create a map visualization of a province or municipality I will need to make it in D3.js. For this I need the GeoJSON data of the provinces and the municipalities of the Netherlands that I've shown in the chapter [Finding and selecting data](https://github.com/benl95/empower/wiki/Finding-and-selecting-data). Below I will explain the code that I've written to create a map visualization. 

```js
		const svg = select(this.myRef.current);
		const data =
			this.state.currentData === 'main'
				? this.props.MainData
				: this.props.MinorData;
		const productionData = this.props.ProductionData;
		const width = this.props.width;
		const height = this.props.height;

```

First off I start by assigning a ref to the variable svg. Refs provide a way to access DOM nodes or React elements created in the render method. Since D3.js is a library that library that uses the DOM to create visualizations this is needed. 

For the data I will use the two datasets that contain GeoJSON about the municipalities and provinces. These will be passed as a prop to make it a dynamic visualization component. For the map visualization I will be using two views, one to visualize the province Flevoland and one to visualize the municipalities of Flevoland. To make this possible I used state to use the proper dataset depending on the state.

To make the map a chloropleth map I will be using the production dataset to give the province and municipalities shades of green depending on the amount of production.

```js

		const projection = geoMercator().fitSize([width, height], data);
		const pathGenerator = geoPath().projection(projection);

```

To visualize the map the map, a projection is necessary to transform spherical polygonal geometry to planar polygonal geometry. D3 provides implementations of several classes of standard projections. The path generator is needed to draw the visualization to the canvas. 

```js

		svg.selectAll('.municipality')
			.data(data.features)
			.join('path')
			.attr('class', 'municipality')
			.attr('d', (feature) => pathGenerator(feature))
			.attr('stroke', '#ffffff')
			.attr('fill', (d) => {
				let id = d.properties.id;
				let productionId = productionData.Data.find(
					(production) => production.id === id
				);
				let sunProduction = productionId.zon;
				let windProduction = productionId.wind;
				let bioProduction = productionId.biogas;
				let totalProduction =
					sunProduction + windProduction + bioProduction;
				if (totalProduction <= 1499) {
					return '#ABEFAB';
				} else if (totalProduction <= 2999) {
					return '#88E588';
				} else if (totalProduction <= 4499) {
					return '#5BD85E';
				} else if (totalProduction <= 5999) {
					return '#34C13B';
				} else if (totalProduction >= 7499) {
					return '#20A52C';
				} else if (totalProduction >= 9000) {
					return '#1E5916';
				}
			})
			.append('title')
			.text((d) => d.properties.id);

```

To draw the visualization I will be assigning data-driven transformations to the svg variable. To transform the map visualization into a chloropleth map I wrote a function that uses the .find() method to find a match between the production dataset and the GeoJSON dataset based on the id of an object. When a match is found the data that is needed from the production dataset will be stored into variables and concatenated with each other to determine the total production of energy for a province or municipality.
The total production is used in a if/else statement to determine which shade of green is to be returned.
