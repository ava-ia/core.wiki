Extract the relation value of a determinate *array* key list:

**Example**
```js
import { relation } from 'ava-ia/lib/helpers'

const { location, when } = relation(['when', 'location'], state);
```

**Definition**
```js
'use strict';

export default (keys, state) => {
  const relations = state.relations || {};
  let found = {};
  keys.filter(key => relations[key] ? found[key] = relations[key].text : null)

  return found;
}
```