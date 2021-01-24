## Akcje i redutkory

### setAnswers

Akcja przyjmuje dwa argumenty:
 * `answers` - tablica zawierająca odpowiedzi użytkowników;
 * `counter` - liczba przesłanych odpowiedzi od użytkowników.

Argumenty te przekazane są do reduktora `SET_ANSWERS`, który ustawia wartości w storze.
```js
const setAnswers = ( answers, counter ) => ...
```

