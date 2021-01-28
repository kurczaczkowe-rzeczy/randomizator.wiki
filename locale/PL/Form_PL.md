## Akcje i reduktory

### getFormName

Akcja przyjmuje dwa parametry: 
 * `userID` - identyfikator twórcy formularza;
 * `formID` - identyfikator formularza.

Akcja pobiera dane użytkownika z firebase po czym wywołuje reduktor `GET_FORM_NAME`, który ustawia w storze
nazwę danego formularza. W przypadku niepowodzenia pobrania informacji z firebase'a wywoływany 
jest reduktor `ERROR_FORM_DONT_EXIST`.
```js
const getFormName = ( userID, formID ) => ...
```

### setFormName

Akcja przyjmuje dwa parametry: 
 * `formName` - nazwa danego formularza;
 * `docID` - identyfikator dokumentu, w którym są zamieszczone informacje na temat formularza.

Akcja wywołuje reduktor `GET_FORM_NAME`, który ustawia nazwę danego formularza.
```js
const setFormName = ( formName, docID ) => ...
```
