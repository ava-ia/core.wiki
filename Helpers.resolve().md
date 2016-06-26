A shortcut method for auto resolve promises when we only have one *intent*:

### Definition
```js
'use strict';

export default (state) => new Promise( (resolve, reject) => {
  if (state.intents && state.intents.length === 1) resolve(state);
});
```