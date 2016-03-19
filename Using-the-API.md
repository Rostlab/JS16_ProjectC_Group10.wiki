# Modal
##Show the modal
This method launches a bootstrap modal. Internally this function is used when clicking on a character or city. 
```javascript
mymap.showModal(callback, information, cssclass)
```
###callback
This function is invoked after launching the modal. 
```
function (modal, information) {
  var body = modal.find(".modal-body"); // Body Element
}
```

###information
This object is passed as second object to the callback function. Should have the property name, which is used to display he modal title.

###cssclass
This string is added to the className of the modal. Internally used to display icons in front of the modal title.

##Hide the modal
This function hides the modal. When the modal is hidden nothing will happen.

```javascript
mymap.hideModal()
```

# Characters
##Search for a character
```javascript
mymap.searchCharacter(name)
```

##Add a character

You have to pass the character information given by searchCharacter. This adds the character to the list and displays the information on the map. Also focusOnCharacter is performed. The ID of the new character is returned.

```javascript
mymap.addCharacter(character)
```


##Zoom in on character

```javascript
mymap.focusOnCharacter(id)
```

##Remove a character

This function removes the character from the list and all pins from the map. The id is returned by addCharacter. 

```javascript
mymap.removeCharacter(id)
```

##Show a character

```javascript
mymap.showCharacter(id)
```
##Hide a character

```javascript
mymap.hideCharacter(id)
```
##Toggle a character
```javascript
mymap.toggleCharacter(id)
```
##Remove all characters
```javascript
mymap.removeAllCharacters()
```

##Show all Characters
```javascript
mymap.showAllCharacters()
```

##Hide all Characters
```javascript
mymap.hideAllCharacters()
```

# Refresh map display
##Updates the map
(by updating **paths**, characters, realms):

```javascript
mymap.updateMap([array] range)
```
# Realms
##Show realms
```javascript
mymap.showRealms([bool] color)
```
##Hide realms
```javascript
mymap.hideRealms()
```
##Toggle realms
```javascript
mymap.toggleRealms()
```
# Credits:
```javascript
> mymap.getCredits()
< "GoT Map by Maximilian Bandle, Alexander Beischl und Tobias Piffrader"
```