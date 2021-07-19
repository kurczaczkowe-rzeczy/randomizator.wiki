## Imports order in js files
```jsx
// Third-party libraries imports
import { ... } from 'react';
import { ... } from 'prop-types';
import { ... } from 'react-redux';
import { ... } from 'react-router';

// Utils imports
import util from 'utils/*';
import hook from 'hooks/*';
import store from 'store/*';
import hoc from 'hocs/*';
import config from 'config/*';
import misc from 'miscs/*';
import asset from 'assets/*';
import types from 'types/*';
import constants from 'constants';

// Own containers, pages and components imports
import Component from 'components/*';
import Container from 'containers/*';
import Page from 'pages/*';

// Local imports
import messages from './ComponentName.messages';
import styles from './componentName.module.scss';
import classes from './ComponentName.styles';
import classes from './ComponentName.utils';
```

## Props order when use component

```jsx
<Component
  booleanTrue
  booleanWithValue={ false }
  booleanFromVariable={ boolean }
  number={ 12 }
  numberFromVariable={ number }
  string="string"
  stringFromVariable={ string }
  object={{ number: 12, string: 'abc' }}
  objectFromValue={ object }
  array={[ 'a', 'r', 'r', 'a', 'y' ]}
  arrayFromVariable={ array }
  node={ <SomeTag /> }
  nodeFromVariable={ node }
  function={() => { doSth(); }}
  functionFromVariable={ func }
/>
```

## Props order in component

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
