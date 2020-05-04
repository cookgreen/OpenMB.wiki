# Summary
# Parts
## UI Layout Xml File


## UI Script File
### Entry Function
Entry function for UI is `uiInit` function, you can add some init code in this function

### Event Change Function
You can capture the UI event change in `uiEventChanged` function, this function needs two paramters:  
Param 1: widgetID  
Param 2: value  

#### Example:  
```
function uiEventChanged
  store_input_param %widgetID 1
  store_input_param %value 2 
end
```
