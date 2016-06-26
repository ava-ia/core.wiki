A dictionary for use with `action.type` property:

**Use case**
```js
import { entities } from 'ava-ia/lib/helpers'

...
state.action = {
  ...
  type: entities.knowledge,
  ...
};
...
```

**Definition**
```
'use strict';

export default {
  request: 0,

  person: 1,
  location: 2,
  object: 3,
  knowledge: 4,
}
```