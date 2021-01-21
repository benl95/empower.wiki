To show the composition of the amount of energy that is produced in a province or municipality a donut chart has to be visualized as shown in the design  below:

<img width="315" alt="Schermafbeelding 2021-01-21 om 07 58 36" src="https://user-images.githubusercontent.com/43675725/105314706-82b8e000-5bbe-11eb-8f2e-bd159e19db09.png">

To create the donut chart I used the `d3.pie()` function to draw the pie chart. To transform the pie chart into a donut chart I set the `innerRadius` on the `d3.arc()` function to 70 to create a donut chart. The donut chart as of right now is created with dummy data but I couldn't get it to work to render the donut chart dynamically based on the province/municipality that is clicked. I tried for two days but, decided to use a SVG image to 'fake' the visualization because I was running out of time for the deadline. 

```js

		const svg = select(this.myRef.current);
		const data = [10, 30, 60];
		const width = this.props.width;
		const height = this.props.height;
		const radius = Math.min(width, height) / 4;
		const g = svg
			.append('g')
			.attr('transform', 'translate(' + width / 2 + ',' + height / 2 + ')');

		const color = d3.scaleOrdinal(['#FFD400', '#F79F39', '#129BDB']);

		const pie = d3.pie();

		const arc = d3.arc().innerRadius(70).outerRadius(radius);

		const arcs = g
			.selectAll('arc')
			.data(pie(data))
			.enter()
			.append('g')
			.attr('class', 'arc');

		arcs
			.append('path')
			.attr('fill', function (d, i) {
				return color(i);
			})
			.attr('d', arc);

```

To visualize the data in SVG I imported the SVG image and turned the SVG into a component to render it to the screen. For this I used the package `SVGR`. 

The component is then rendered to the screen as shown below:

```js

class SpecificData extends React.Component {
	render() {
		return (
			<div className="dataContainer">
				<h1>Flevoland</h1>
				<SvgSpecificData width={275} height={1000} />
			</div>
		);
	}
}

```

