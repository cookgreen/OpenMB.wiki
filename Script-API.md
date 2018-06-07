# Introduction:
AMGE has a individual script system like `lua` or `python`

# Basic Information
## Global Variable
Each global variable in the script file started with `$`
## Local Variable
Each local variable in the script file started with `%`
## Register Variable
There are 9 register variable in the system, you can store some specific value in them  

Register Variable|Description  
-----------------|-----------  
`reg0`|Global Register Variable #1  
`reg1`|Global Register Variable #2  
`reg2`|Global Register Variable #3  
`reg3`|Global Register Variable #4  
`reg4`|Global Register Variable #5  
`reg5`|Global Register Variable #6  
`vect1`|Global Vector Variable #1  
`vect2`|Global Vector Variable #2  
`vect3`|Global Vector Variable #3  
`vect4`|Global Vector Variable #4  

# API:  
Script Command|Param|Description  
--------------|------|------  
`add_light`|**#1**: Light Type<br>**#2**: Light Name<br>**#3**: Light Position Vector<br>**#4**: Light Direction Vector |Add a specific light to the scene with specific name  
`assign`|**#1**: Variable Name<br>**#2**: Variable value|Assign a value to a specific variable   
`call`|**#1**: Function Name|Call a function with specific name   
`end`|None|End Syntax   
`function`|**#1**: Function Name|Start a function code region, and end with `end`   
`loop`|**#1**: Start Value<br>**#2**: End Value<br>**#3**: Step|Start a loop code region, and end with `end` 
`remove_light`|**#1**: Light Name|Remove a light with specific name   
`spawn`|**#1**: Character Type<br>**#2**: Character ID<br>**#3**: Character Team<br>**#4**: Spawn Position X<br>**#5**: Spawn Position Y<br>**#6**: Spawn Position Z|Spawn a character with specific id and name 
`store`|**#1**: Destion Value<br>**#2**: Source Value|Store value to destion value from source value   