To create the map visualization GeoJSON about the Netherlands is necessary. For GeoJSON data I will be using the following datasets that provides longitudes and latitudes of the provinces and municipalities Netherlands that are needed to create the visualization. 

* [GeoJSON Data for the provinces of holland](https://cartomap.github.io/nl/wgs84/provincie_2020.geojson) 
* [GeoJSON Data for the municipalities of holland](https://cartomap.github.io/nl/rd/gemeente_2016.topojson)

Example data:

```

"type": "Feature",
			"geometry": {
				"type": "Polygon",
				"coordinates": [
					[
						[5.795, 52.807],
						[5.819, 52.788],
						[5.85, 52.785],
						[5.922, 52.751],
						[5.943, 52.715],
						[5.965, 52.694],
						[5.934, 52.676],
						[5.984, 52.657],
						[5.964, 52.639],
						[5.832, 52.613],
						[5.663, 52.613]
			},
			"properties": {
				"statcode": "PV24",
				"id": "Flevoland",
				"jrstatcode": "2020PV24",
				"rubriek": "provincie",
				"FID": "cbs_provincie_2020_gegeneraliseerd.5"
			}
		}
	]
}

```

For the energy production numbers the dataset that is provided will be used to create a visualization, to show the composition of energy that is produced. To make a the data usable in a developer environment I converted the Excel file to JSON using a converter tool. The data looks as following in JSON:

```
		{
			"id": "Noordoostpolder",
			"Code": "171",
			"zon": 209,
			"biogas": 52,
			"wind": 3516
		}
```

These two datasets will be used to create the visualizations. The data visualization tool provided more data visualizations as well but these will be shown in SVG because my skills in D3 are limited right now and I would need more time for that. 