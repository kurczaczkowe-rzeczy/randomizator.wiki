## Akcje i reduktory

### getFormName

Akcja posiada parametr `id`, który jest identyfikatorem użytkownika.

Akcja pobiera z firebase nazwę twórcy i wywołuje reduktor `GET_USER_NAME` ustawiający w storze nazwę twórcy formularza.
```js
const getUserName = ( id ) => ...
```
