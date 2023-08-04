# SETTER PARAMETERS

#### Switches off the feature selector and drawing manager within the map service.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'deactivateShowNeighbors',
});
```

#### Makes all visible layers on the map invisible.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'hideAllVisibleLayers',
});
```

#### Makes a specific layer invisible on the map, identified by its unique identifier (guid) or by its name.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'hideLayer',
  guid?: string,
  name?: string,
});
```

#### Makes a specific layer invisible on the map, identified by its name - *(DEPRECATED)*.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'hideLayerByName',
  name: string,
});
```

#### Makes a specific layer invisible on the map, identified by its unique identifiers (guids) or by its names.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'hideLayers',
  guids?: string[],
  names?: string[],
});
```

#### Hides a marker displayed on the map.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'hideMarker',
});
```

#### Hides the translation bar.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'hideTranslateBar',
  hide: boolean,
});
```

#### Removes a drawing from the GeoJson data.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'removeDrawingGeoJson',
});
```

#### Removes a specific layer.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'removeLayer',
  guid?: string,
  name?: string,
});
```

#### Removes multiple layers.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'removeLayers',
  guids?: string[],
  names?: string[],
});
```

#### Changes the map size.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'resizeMap',
});
```

#### Modifies the map's center.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'setCenter',
  epsg: string,
  lat: number,
  lon: number,
  scale?: number,
  zoom: number,
  showMarker: boolean,
  markerColor?: string, 
});
```

#### Sets the extent of the map.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'setExtent',
  epsg?: string,
  extent: number[],
});
```

#### Changes the language setting of the map interface.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'setLanguage',
  language: string, // ('en', 'no')
});
```

#### Provides a new JWT token for the map service.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'setJwt',
  token: string,
});
```

#### Enables or disables map animations.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'setMapAnimation',
  active: boolean,
});
```

#### Reveals a layer by its unique identifier (guid) or by its name.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'showLayer',
  guid?: string,
  name?: string
});
```

#### Reveals a layer by its name - *(DEPRECATED)*.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'showLayerByName',
  name: string,
});
```

#### Reveals multiple layers identified by their unique identifiers (guids) or by its names.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'showLayers',
  guids?: string[],
  names?: string[],
});
```

#### Enables the functionality to display a marker on a click and hide the marker when it's inactive.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'showMarkerWhenClick',
  active: boolean,
  markerColor: string,
});
```

#### Activates the feature to show neighbors.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'showNeighbors',
  bruksnummer: string,
  festenummer: string,
  gaardsnummer: string,
  kommunenummer: string,
  seksjonsnummer: string,
});
```

#### Shows a property on the map.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'showProperty',
  bruksnummer: string,
  festenummer: string,
  gaardsnummer: string,
  kommunenummer: string,
  seksjonsnummer: string,
});
```

#### Uploads GeoJson data for drawing.
```javascript
const data = {
      type: 'FeatureCollection',
      features: [
        {
          type: 'Feature',
          geometry: {
            type: 'Point',
            coordinates: [10.424242651312149, 63.43525321967451],
          },
          properties: {
            style: {
              fill: { color: 'rgba(0,0,0,0.75)' },
              stroke: { color: 'rgba(0,0,0,1)', width: 2 },
              image: { radius: 7, fill: { color: 'rgba(0,0,0,1)' } },
              text: '',
              textSize: 16,
            },
          },
          id: '3d34a05a-6e26-6943-10e7-ba8a3e48ba34',
        },        
      ],
    };

this.giparams = JSON.stringify({
  giParamId: 'uploadDrawingGeoJson',
  data: JSON.stringify(data)
});
```

#### Uploads GeoJson data.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'uploadGeoJson',
  layerName: string,
  features: string,
  jsonStyle?: string,
  featureInfoElements?: string,
  featureInfoTitle?: string,
  version?: string,
  typeName?: string,
  cluster?: boolean,
  clustercount?: boolean,
  clusterdistance?: number,
  clusterstyleurl?: string,
  layerOrder?: number,
});
```

#### Allows the map to zoom in or out.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'zoomIn',
});

this.giparams = JSON.stringify({
  giParamId: 'zoomOut',
});
```

#### Switches off the map hover information.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'deactivateHoverInfo',
  hide: boolean,
});
```

#### Adjusts the click pixel tolerance on the map.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'setClickPixelTolerance',
  clickPixelTolerance: number,
});
```

#### Sets the popover parameters.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'setPopoverParams',
  layerName: string,
  template: string,
  popoverColor: string,
});
```

#### Start / stop geolocation.
```javascript
this.giparams = JSON.stringify({
  giParamId: 'geolocation',
  active: boolean,
  accuracyCircleFillColor?: string,
  geolocationImageSrc?: string,
  geolocationImageScale?: number,
});
```