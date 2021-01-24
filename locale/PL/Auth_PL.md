## Akcje i reduktory

### signIn

Akcja przyjmuje argument `credentials` zawierający dane autoryzacyjne w usłudze Firebase. Korzystając z udostępnionych
funkcji autoryzuje użytkownika po czym zapisuje go poprzez reduktor `LOGIN_SUCCESS` w storze. Gdy autoryzacja nie przebiegnie pomyślnie
wywołuje ona reduktor `LOGIN_ERROR` zapisujący błąd w storze. Po zapisaniu błędu w storze zostanie on wyświetlony poniżej pól
w formularzu logowania.
```js
const signIn = ( credentials ) => ...
```
### signOut

Akcja wylogowuje użytkownika z aplikacji oraz usuwa informacje ze stora poprzez wywołanie reduktora `LOGOUT_SUCCESS`.
```js
const signOut = () => ...
```

