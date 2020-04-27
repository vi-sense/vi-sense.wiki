## API
This page documents the interface between frontend and backend through endpoints.
The structure of the api consists of two rest endpoints and a endpoint for the model files. 

### RoomModel
#### `/models` - queries all available room models

```javascript 
// Response
[
  {
    "ID": 1,
    "Sensors": null,
    "Name": "Model Name",
    "Description": "Model Description",
    "Url": "files/model-name/model.zip",
    "ImageUrl": "files/model-name/thumbnail.png"
   },
   ...
]
```

#### `/models/:id` - queries a specifiy model with a given integer id and all the containing sensors

```javascript
// Response
{
  "ID": 1,
  "Sensors": [
    {
      "ID": 1,
      "RoomModelID": 1,
      "Data": null,
      "MeshID": "nodeid",
      "Name": "Sensor Name",
      "Description": "Sensor Description",
      "MeasurementUnit": "bar | °C | l | ..."
    },
    ...
  ],
  "Name": "Model Name",
  "Description": "Model Description",
  "Url": "files/model-name/model.zip",
  "ImageUrl": "files/model-name/thumbnail.png"
}

```

### Sensor
#### `/sensors` - queries all available sensors

```javascript
// Response
[
    {
      "ID": 1,
      "RoomModelID": 1,
      "Data": null,
      "MeshID": "nodeid",
      "Name": "Sensor Name",
      "Description": "Sensor Description",
      "MeasurementUnit": "bar | °C | l | ..."
    },
    ...
]
```

#### `/sensors/:id` - queries a specifiy sensor with a given integer id and all the containing data

```javascript
// Response
{
  "ID": 1,
  "RoomModelID": 1,
  "Data": [
    {
      "ID": 1,
      "SensorID": 1,
      "Value": 0.000,
      "Date": "1970-01-01T00:00:00Z"
    },
    ...
  ],
  "MeshID": "nodeid",
  "Name": "Sensor Name",
  "Description": "Sensor Description",
  "MeasurementUnit": "bar | °C | l | ..."
}
```

### Model Files
#### `/files/<model-name>/model.zip`
Responds with the specified model. This route can be queried for a model through the `/models/` endpoint.

#### `/files/<model-name>/thumbnail.png`
Responds with a thumbnail image of the specified model. This route can be queried for a model through the `/models/` endpoint.