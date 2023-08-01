# GETTER PARAMETERS

#### Retrieves the center of the map
```javascript
this.giparams = JSON.stringify({
  giParamId: 'getCenter',
});
```

_Returned event data_
```javascript
data = {
    "mapCenter": {
        "epsg": "EPSG:25832",
        "lon": 584472,
        "lat": 7001764,
        "zoom": 5,
        "scale": 2560000
    },
    "mapOutputId": "mapCenter"
}

mapOutputData(data: any): void {
  if (data['mapOutputId'] === 'mapCenter') {
    // ...
  }
}
```

#### Activates or deactivates the capture of click coordinates on the map
```javascript
this.giparams = JSON.stringify({
  giParamId: 'getClickCoordinates',
  active: boolean,
});
```

_Returned event data_
```javascript
data = {
    "mapClickedCoordinates": {
        "coordinate": [
            587748.5742187499,
            6942447.1640625
        ],
        "pixel": [
            782.33984375,
            487.6171875
        ],
        "client": [
            890.30859375,
            592.6171875
        ],
        "epsg": "EPSG:25832",
        "zoom": 5
    },
    "mapOutputId": "mapClickedCoordinates"
}

mapOutputData(data: any): void {
  if (data['mapOutputId'] === 'mapClickedCoordinates') {
    // ...
  }
}
```

#### Retrieves the extent of the map
```javascript
this.giparams = JSON.stringify({
  giParamId: 'getExtent',
  epsg?: string,
});
```

_Returned event data_
```javascript
data = {
    "mapExtent": {
        "epsg": "EPSG:25832",
        "extent": [
            58104.5,
            6730964,
            1110839.5,
            7272564
        ]
    },
    "mapOutputId": "mapExtent"
}

mapOutputData(data: any): void {
  if (data['mapOutputId'] === 'mapExtent') {
    // ...
  }
}
```

#### Retrieves the overlay layers of the map
```javascript
this.giparams = JSON.stringify({
  giParamId: 'getMapLayers',
});
```

_Returned event data_
```javascript
data = {
    "mapLayers": [
       { ... },
    ],
    "mapOutputId": "mapLayers"
}

mapOutputData(data: any): void {
  if (data['mapOutputId'] === 'mapLayers') {
    // ...
  }
}
```

#### Retrieves the geometry of an object
```javascript
this.giparams = JSON.stringify({
  giParamId: 'getObjectGeometry',
  active: boolean,
});
```

_Returned event data_
```javascript
data = {
    "objectGeometry": { ... },
    "mapOutputId": "objectGeometry"
}

mapOutputData(data: any): void {
  if (data['mapOutputId'] === 'objectGeometry') {
    // ...
  }
}
```

#### Retrieves the project configuration
```javascript
this.giparams = JSON.stringify({
  giParamId: 'getProjectConfig',
  active: boolean,
});
```

_Returned event data_
```javascript
data = {
    "projectConfig": { ... },
    "mapOutputId": "projectConfig"
}

mapOutputData(data: any): void {


  if (data['mapOutputId'] === 'projectConfig') {
    // ...
  }
}
```

#### Retrieves the property information of an object
```javascript
this.giparams = JSON.stringify({
  giParamId: 'getPropertyInfo',
  active: boolean,
});
```

_Returned event data_
```javascript
data = {
    "propertyInfo": { ... },
    "mapOutputId": "propertyInfo"
}

mapOutputData(data: any): void {
  if (data['mapOutputId'] === 'propertyInfo') {
    // ...
  }
}
```

#### Retrieves information about a point
```javascript
this.giparams = JSON.stringify({
  giParamId: 'getPointInfo',
  active: boolean,
});
```

_Returned event data_
```javascript
data = {
    "pointInfo": { ... },
    "mapOutputId": "pointInfo"
}

mapOutputData(data: any): void {
  if (data['mapOutputId'] === 'pointInfo') {
    // ...
  }
}
```

#### Retrieves Saks information
```javascript
this.giparams = JSON.stringify({
  giParamId: 'getSaksInfo',
  knr: string,
  planid: string,
});
```

_Returned event data_
```javascript
data = {
    "saksInfo": { ... },
    "mapOutputId": "saksInfo"
}

mapOutputData(data: any): void {
  if (data['mapOutputId'] === 'saksInfo') {
    // ...
  }
}
```

#### Retrieves the chosen search result
```javascript
this.giparams = JSON.stringify({
  giParamId: 'getChosenSearchResult',
  active: boolean,
});
```

_Returned event data_
```javascript
data = {
    "chosenSearchResult": { ... },
    "mapOutputId": "chosenSearchResult"
}

mapOutputData(data: any): void {
  if (data['mapOutputId'] === 'chosenSearchResult') {
    // ...
  }
}
```

#### Retrieves the visible layers on the map
```javascript
this.giparams = JSON.stringify({
  giParamId: 'getVisibleLayers',
  active: boolean,
});
```

_Returned event data_
```javascript
data = {
    "visibleLayers": [
      { ... },
    ],
    "mapOutputId": "visibleLayers"
}

mapOutputData(data: any): void {
  if (data['mapOutputId'] === 'visibleLayers') {
    // ...
  }
}
```

#### Transforms coordinates from one spatial reference to another
```javascript
this.giparams = JSON.stringify({
  giParamId: 'getTransformCoordinates',
  fromEpsg: string,
  toEpsg: string,
  coordinates: number[],
});
```

_Returned event data_
```javascript
data = {
    "coordinates": [
        10.109541122770539,
        59.80633928908478
    ],
    "mapOutputId": "transformCoordinates"
}

mapOutputData(data: any): void {
  if (data['mapOutputId'] === 'transformCoordinates') {
    // ...
  }
}
```

#### Retrieves the start of a map move
```javascript
this.giparams = JSON.stringify({
  giParamId: 'getMapMoveStart',
  active: boolean,
});
```

_Returned event data_
```javascript
data = {
    "mapOutputId": "mapMoveStart"
}

mapOutputData(data: any): void {
  if (data['mapOutputId'] === 'mapMoveStart') {
    //

 ...
  }
}
```

#### Retrieves the end of a map move
```javascript
this.giparams = JSON.stringify({
  giParamId: 'getMapMoveEnd',
  active: boolean,
});
```

_Returned event data_
```javascript
data = {
    "mapOutputId": "mapMoveEnd",
    "extent": [
        10.38607418832841,
        63.41947665736146,
        10.477919652427957,
        63.43754761711075
    ],
    "center": {
        "epsg": "EPSG:32632",
        "lon": 571463.8558368683,
        "lat": 7034133.836538312,
        "zoom": 13,
        "scale": 10000
    }
}

mapOutputData(data: any): void {
  if (data['mapOutputId'] === 'mapMoveEnd') {
    // ...
  }
}
```
