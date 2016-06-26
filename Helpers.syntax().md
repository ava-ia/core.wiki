A method for sentence matching a *array* of rules

### Example
```js
import { syntax } from 'ava-ia/lib/helpers'

const RULES = [
  'translate [Preposition]? [Demonym]',
  'translate * [Preposition] [Demonym]',
];

const match = syntax(state.sentence, RULES);
```

#### Basic matching
term-term matches use normalised & non-normalised text as a direct lookup:
```javascript
let matches = nlp.text('John eats glue!').match('john eats glue')
match[0].text()
//"John eats glue"
```

#### POS matching
you can loosen a search by any matching part-of-speech, allowing you to find all the things john eats, for example:
```js
let matches = syntax(state.sentence, ['john eats [Noun]'])
```

#### Alias matching
you can loosen a search further, for words that 'mean' the same, using the fledgling nlp_compromise 'alias' feature. Different conjugations, forms, and synonyms are tentatively supported.
```js
syntax(state.sentence, ['john ~eat~ glue'])
```

#### Wildcard matching
The `.` character means 'any one term'.
```js
syntax(state.sentence, ['john . glue'])
```

The `*` means 'all terms until'. It may be 0.
```js
syntax(state.sentence, ['john * eats'])
```

#### Optional matching
The `?` character at the end of a word means it isn't necessary to be there.
```js
syntax(state.sentence, ['john always? eats glue'])

syntax(state.sentence, ['john [Adverb]? eats glue'])
```

#### List of options
`(word1|word2)` parentheses allow listing possible matches for the word
```js
syntax(state.sentence, ['john (eats|sniffs|wears) .']);
```

#### Location flags
A leading `^` character means 'at the start of a sentence'.
```js
syntax(state.sentence, ['^john eats ...']);
```

An ending `$` character means 'must be at the end of the sentence'.
```js
syntax(state.sentence, ['eats glue$'])
```


### Definition
```js
'use strict';

import Compromise from 'nlp_compromise';

export default (sentence, rules) => {
  if (!Array.isArray(rules)) rules = [rules];
  let match;
  const rootSentence = Compromise.text(sentence).root();

  rules.map( rule => {
    const matches = Compromise.text(rootSentence).match(rule);
    if (matches.length > 0 && matches[0] !== null) match = matches[0].text()
  });

  return (match);
};
```