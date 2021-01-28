## Akcje i reduktory

### clearDraw

Akcja wywołuje reduktor `CLEAR_DRAW_RESULT` czyszczący pola z wylosowanymi wartościami.
```js
const clearDraw = () => ...
```

### setDrawResult

Akcja pobiera ze stora odpowiedzi użytkowników, po czym sprawdza, czy zostały wprowadzone jakieś filtry (tagi). Jeśli takowe
są, następuje przefiltrowanie wyników. Kolejno sprawdzana jest tablica przefiltrowanych wyników. Jeśli któreś z pól
otrzyma pustą tablicę zostanie wywołany reduktor `ERROR_DRAW_RESULT` wyświetlający  pod polem informacje o pustej tablicy.
Bez względu na to, czy są filtry, czy ich nie ma, losowane są wartości do wszystkich pól. Wynik losowania
zapisywany jest przez reduktor `DRAW_RESULT` w storze.
```js
const setDrawResult = () => ...
```

### addTag

Akcja wywołuje reduktor `ADD_TAG`, który dokłada do listy istniejących w storze tagów, ten przekazany
przez akcję.
```js
const addTag = ( tag ) => ...
```
### removeTag

Akcja wywołuje reduktor `REMOVE_TAG`, który usuwa tag o podanym indeksie z listy istniejących w storze tagów.
```js
const removeTag = ( index ) => ...
```

### setTags

Akcja wywołuje reduktor `SET_TAGS`, który nadpisuje listę tagów. Używany głównie do zmiany kolejności wyświetlonych tagów.
```js
const setTags = () => ...
```

## Funkcje pomocnicze

### filterArrayByTag

Funkcja filtruje podaną tablicę przez dostarczoną listę tagów.
```js
const filterArrayByTag = () => ...
```

### randomItem

Funkcja losuje indeks, a później wyciąga element z tablicy o wylosowanym indeksie.
```js
const randomItem = () => ...
```
