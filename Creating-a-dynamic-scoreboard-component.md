To make the scoreboard dynamic I created two components for the scoreboard. One for the municipalities and one for the province. To switch between the scoreboards I used state again to determine which component is to be rendered to the screen. 

The Scoreboard components are imported into the map component to make use of the main/minor state. Depending on the state one of two scoreboard components will be rendered to the screen. To do this is used the conditional operator to determine which component should be rendered. 

```js

				{this.state.currentData === 'main' ? (
					<ScoreBoardProvince />
				) : (
					<ScoreBoardMunicipality />
				)}

```