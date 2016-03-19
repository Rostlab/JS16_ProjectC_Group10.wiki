# Map API
Konstruktor([htmlEl] mapEl, [object] options)

## Modal
Show the modal:
```javascript
showModal([callback] function, [object] information, [string] cssclass)
```
Hide the modal:
```javascript
hideModal()
```
## Characters in the map
Add a character:
```javascript
addCharacter([object] character)
```
Remove a character:
```javascript
removeCharacter([object] character)
```
Show a character:
```javascript
showCharacter([object] character)
```
Hide a character:
```javascript
hideCharacter([object] character)
```
Toggle a character:
```javascript
toggleCharacter([object] character)
```
Remove all characters:
```javascript
removeAllCharacters()
```
Zoom in on character:
```javascript
focusOnCharacters()
```

## Paths
Updates the map (by updating **paths**, characters, realms):
```javascript
updateMap([array] range)
```
## Realms
Show realms:
```javascript
showRealms([bool] color, [double] opacity)
```
Hide realms:
```javascript
hideRealms()
```
Toggle realms:
```javascript
toggleRealms()
```
## Credits:
```javascript
getCredits()
```