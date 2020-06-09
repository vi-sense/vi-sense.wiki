
**Idea behind the class:**
- multidirectional communication with callback registration
- separate from vue components, timeline, and babylon
- you can store a value to predefined keys listed in StorageKeys.js
- you can register a callback which will be executed when the value to a specific key changed

**Array Problem**
This approach is working for primitive types pretty well, but what about array handling? For example to store and communicate the sensor selection, we need an array of sensorIds of the selected sensors. I will be notified when a new value/array is set to the SELECTED_SENSORS key via callback, e.g. witch an array with one more sensorId. But which is the new one? This can be found out with a local copy of the array but its not a really good/easie way to go. It would be better to have information about the action which was taken to the array. 

**Other Critics and improvements**
- its annoying to pass the object into every component 
- refactor to a static class/singleton?
- parameter lists?
