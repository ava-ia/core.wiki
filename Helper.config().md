A method for get a determinate key from your `config.json` file.

**Example**
```js
import { config } from 'ava-ia/lib/helpers';

const credentials = config('themoviedb');
console.log(credentials);

// { "url": "https://api.themoviedb.org/", "apikey": "{your_api_key}"  }
```

**Definition**
```js
'use strict';

const file = require(process.cwd() + `/config.json`);

export default (key) => file[key];
```