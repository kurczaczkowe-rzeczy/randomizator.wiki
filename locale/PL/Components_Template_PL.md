## Kolejność importów w plikach js
```jsx
// Importy zewnętrznych bibliotek
import React from 'react';
import PropTypes from 'prop-types';

// Importy funkcji pomocniczych
import util from 'utils/*';
import hook from 'hooks/*';
import store from 'store/*';
import hoc from 'hocs/*';
import config from 'config/*';
import misc from 'miscs/*';
import constants from 'constants';

// Importy własnych komponentów i kontenerów
import Component from 'components/*';
import Container from 'containers/*';
import Page from 'pages/*';

// Importy plików lokalnych
import messages from './ComponentName.messages';
import styles from './componentName.module.scss';
import classes from './ComponentName.styles';
import classes from './ComponentName.utils';
```

## Kolejność własności komponentu podczas jego użycia

```jsx
<Component
  booleanTrue
  booleanWithValue={ false }
  booleanFromVariable={ boolean }
  number={ 12 }
  numberFromVariable={ number }
  string="ciąg znaków"
  stringFromVariable={ string }
  object={{ number: 12, string: 'abc' }}
  objectFromValue={ object }
  array={[ 't', 'a', 'b', 'l', 'i', 'c', 'a' ]}
  arrayFromVariable={ array }
  node={ <SomeTag /> }
  nodeFromVariable={ node }
  function={() => { doSth(); }}
  functionFromVariable={ func }
/>
```

## Kolejność własności komponentu podczas jego tworzenia

```jsx
const Component = ({
  booleans,
  numbers,
  strings,
  objects,
  arrays,
  nodes,
  functions,
}) => {};
```
