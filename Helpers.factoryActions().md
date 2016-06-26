A async promised function which returns the fastest action of a list:

**Example**
```js
import { factoryActions } from 'ava-ia/lib/helpers';
import { forecastYahoo, forecastMSN } from 'ava-ia/lib/actions';

return factoryActions(state, actions);
```

**Definition**
```js
'use strict';

export default async (state, actions) => {
  const promises = actions.map( (action) => action.call(null, state) );

  return await Promise.race(promises);
}
```