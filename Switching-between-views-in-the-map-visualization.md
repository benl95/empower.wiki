To make it possible to switch between views I created two buttons that determine the state of the map component. The state is first initialized in the constructor as shown below.

```js

this.state = { currentData: 'main' };

const data =
			this.state.currentData === 'main'
				? this.props.MainData
				: this.props.MinorData;

```

To switch between states the I used the conditional operator to determine which dataset is to be used depending on the state. If the state is equal to 'main' the MainData set will be used. If the state is 'minor' the MinorData will be used.

```jsx

					<button
						ref={(defaultFocus) => {
							this.defaultView = defaultFocus;
						}}
						id="municipalityButton"
						onClick={() =>
							this.setState({
								currentData: 'main',
							})
						}
					>
						{this.props.FirstButton}
					</button>
					<button
						onClick={() =>
							this.setState({
								currentData: 'minor',
							})
						}
					>
						{this.props.SecondButton}
					</button>

```

To make it possible to switch between states I use setState() on each button to set the state to either 'main' or 'minor'. When a button is clicked state will be updated and the correct dataset will be used. 

