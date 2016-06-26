Method for resolve an *action* using a relation request:

**Example**
```js
import { relation, request } from 'ava-ia/lib/helpers'

...
const { location, when } = relation(RELATIONS, state);
if (!location) {
  request(state, {relation: ['location']});
  return resolve(state);
}}
```

**Definition**
```js
'use strict';
import entities from './entities'

export default (state, request) => {
  state.action = { entity: entities.request, request: request};

  return state;
}
```