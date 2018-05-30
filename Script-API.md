# Introduction:
AMGE has a individual script system like `lua` or `python`

# Basic Information
## Global Variable
Each global variable in the script file started with `$`
## Local Variable
Each local variable in the script file started with `%`

# API:  
Script Command|Param|Description  
--------------|------|------  
`add_light`|**#1**: Light Type<br>**#2**: Light Name<br>**#3**: Light Position X<br>**#4**: Light Position Y<br>**#5**: Light Position Z<br>**#6**: Light Direction X<br>**#7**: Light Direction Y<br>**#8**: Light Direction Z|Add a specific light to the scene with specific name  
`assign`|**#1**: Variable Name<br>**#2**: Variable value|Assign a value to a specific variable   
`call`|**#1**: Function Name|Call a function with specific name   
`end`|None|End Syntax   
`function`|**#1**: Function Name|Start a function code region, and end with `end`   
`loop`|**#1**: Start Value<br>**#2**: End Value<br>**#3**: Step|Start a loop code region, and end with `end` 
`remove_light`|**#1**: Light Name|Remove a light with specific name   
`spawn`|**#1**: Character Type<br>**#2**: Character ID<br>**#3**: Character Team<br>**#4**: Spawn Position X<br>**#5**: Spawn Position Y<br>**#6**: Spawn Position Z|Spawn a character with specific id and name 
`store`|**#1**: Destion Value<br>**#2**: Source Value|Store value to destion value from source value   