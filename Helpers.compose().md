A shortcut for *compose* functions in *sync* mode:

```js
'use strict';

export default (...fns) => val => fns.reduce((acc, fn) => fn(acc), val);
```