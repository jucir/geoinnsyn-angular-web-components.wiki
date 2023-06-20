# Test GeoInnsyn Web Component package

# About The Project - GeoInnsyn Web Components

GeoInnsyn Web Components is a subset of GeoInnsyn (a openlayers based web map client) build as Web Components (for more information about Web Component visit [webcomponents.org](https://www.webcomponents.org/introduction#how-do-i-use-a-web-component-)). This library enables the use of core GeoInnsyn functionality and can be used with any JavaScript library or framework that works with HTML in modern web browsers. 

The solution is based on calling a function with given parameters which then returns structured data such as JSON. Basic user interface is available; such as search, map menu and click information. 

### Prerequisites
To use geo-innsyn-web-components in your project install it via npm:
 ```sh
  npm i @isygis/geo-innsyn-web-components
  ```

### Angular

In angular.json include styles and scripts: 

```json
"styles": [
 "src/styles.scss",
 "../node_modules/@isygis/geo-innsyn-web-components/geo-innsyn-web-components.css"
],

"scripts": [
"../node_modules/@isygis/geo-innsyn-web-components/geo-innsyn-web-components.js"
]
```

In app.modules.ts import: 
```js
import { CUSTOM_ELEMENTS_SCHEMA } from '@angular/core';
// Add CUSTOM_ELEMENTS_SCHEMA to @NgModule
schemas: [CUSTOM_ELEMENTS_SCHEMA]
```

The library does not contain the configuration of the GeoInnsyn project. Therfore you have to point the application to the desired configuration. 
```js
configUrl = 'https://geoinnsyn.no/?project=Plandialog&application=demo&apiKey=XXXXX'; 
```

#### Enabeling use of UI from GeoInnsyn
It's possible to include some UI-components from GeoInnsyn. The availabe components are:
```js
<div class="isygis">
 <isygis-custom-isy-map configurl="{{configUrl}}" [giparams]="giparams" (mapoutput)="mapOutputData($event)"></isygis-custom-isy-map> // Map module
</div>
```
The className must be set to *isygis* which is used to isolate the bootstrap styles in GeoInnsyn. 