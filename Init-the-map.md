#Example
```
var mymap = gotmap("#map", {timeline:"#timeline"});
```
Initiates a map to a DOM element with the `id="map"` and the timeline into another DOM Element.

#Constructor

```
var mymap = gotmap(mapContainer, options);
```

##mapContainer
`mapContainer` either is a string like `#map` which is used to find the element using jQuery or a DOM node to insert the map.

## Options
These are used overwrite the default map behavior:

### Default Behavior
```
var defaultOptions = {
		'filter':false,
		'timeline':false,
		'characterBox':false,
		'cityDetails':function(a,b) {internalHelpers.loadWikiPage(a,b);},
		'characterDetails':function(a,b) {internalHelpers.loadWikiPage(a,b);},
		'defaultPersonImg':'img/persons/dummy.jpg',
		'deadPersonImg':'img/persons/skull.png',
		'cityDataSource':'https://got-api.bruck.me/api/cities',
		'realmDataSource':'https://got-api.bruck.me/api/realms',
		'pathDataSource':'https://got-api.bruck.me/api/paths',
		'episodeDataSource':'https://got-api.bruck.me/api/episodes/',
		'characterDataSource':'https://got-api.bruck.me/api/characters/',
		'bgTiles':'https://raw.githubusercontent.com/Rostlab/JS16_ProjectC_Group10/develop/tiles/bg/{z}/y{y}x{x}.png',
		'labelTiles':'https://raw.githubusercontent.com/Rostlab/JS16_ProjectC_Group10/develop/tiles/labels/{z}/y{y}x{x}.png',
		'errorTile':'https://raw.githubusercontent.com/Rostlab/JS16_ProjectC_Group10/develop/tiles/blank.png',
		'characterColors':['#F44336', '#2196F3', '#4CAF50', '#212121', '#7C4DFF', '#F8BBD0', '#FBC02D', '#795548', 
		'#00796B', '#536DFE', '#FFFFFF', '#FF5722']
	};
```
### filter
A string like `#filter` which is used to find the element using jQuery or a DOM node to use as input element. The specified element should be a `<input />`

### timeline
A string like `#timeline` which is used to find the element using jQuery or a DOM node to use as timeline container. 
GotMap automatically inserts the slider structure and adds the class `gotmap-timeline`:
```
<div id="timeline" class="gotmap-timeline">
  <div class="ui-slider ui-slider-horizontal ui-widget ui-widget-content ui-corner-all">
    ...
  </div>
  <p>S1E1: Winter Is Coming - S1E2: The Kingsroad (TV)</p>
</div>
```

###characterBox
A string like `#characters` which is used to find the element using jQuery or a DOM node to use as character list. 
GotMap automatically adds the class `gotmap-character`:

###cityDetails
You can provide a callback function which is invoked when clicking on a city

```
function (modal, city) {
  var body = modal.find(".modal-body"); // Body Element
  var name = city.name; // City Name (all DB attributes are accessible)
}
```

###characterDetails
You can provide a callback function which is invoked when clicking on a character

```
function (modal, character) {
  var body = modal.find(".modal-body"); // Body Element
  var name = character.name; // Character Name (all DB attributes are accessible)
}
```