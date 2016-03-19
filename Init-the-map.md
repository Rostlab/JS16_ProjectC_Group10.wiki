#Make a new map

```
var mymap = gotmap([string] mapContainer, [object] options);
```

mapContainer either is a string like ´´´#map´´´ or a DOM node to insert the map.

# Options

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