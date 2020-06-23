## Code Example:  
```
	<Menu id="mnu_start_game">
		<Title>Welcome to OpenMB, please choose the game difficult before starting game.</Title>
		<Logic>mnu_start_game.script</Logic>
		<Children>
			<MenuItem id="mni_start_game_easy">Easy</MenuItem>
			<MenuItem id="mni_start_game_medium">Medium</MenuItem>
			<MenuItem id="mni_start_game_hard">Hard</MenuItem>
			<MenuItem id="mni_return">Return</MenuItem>
		</Children>
	</Menu>
```
## Elements:  
### `<Menu>` Element
Each menu should start with a element named `<Menu>` and end with a `</Menu>`  
There is only one attribute called `id` in `<Menu>` which set the menu id  
### `<Title>` Element  
### `<Logic>` Element  
### `<Children>` Element
### `<MenuItem>` Element  