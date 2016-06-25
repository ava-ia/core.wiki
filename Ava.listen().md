### Ava.listen()

The purpose of this method is *communicate* with Ava. Just receive one `string` parameter and returns a Promise. 

```js
ava.listen('Do you know if tomorrow will rain in Bangkok?')
  .then(state => console.log(state))
  .catch(error => console.log(state))
```

If promise is successful will return a `object` with the state which contains the result of the processor and intents. The attributes of the *state* are:

  - `rawSentence`: contains an *string* with the origin sentence.
  - `language`: contains an *string* ISO code for language (cca2) of the sentence.
  - `sentence`: contains an *string* sentence translated to english
  - `taxonomy`: If `config.json` contains your [AlchemyAPI]() code containing an *array* of taxonomies.
  - `classifier`: contains an array of terms for identify the sense of the sentence.
  - `type`: *declarative*, *interrogative* or *exclamative* sentence.
  - `topics`: contains an *array* of most important terms of the sentence.
  - `tokens`: contains an *array* of rooted terms.
  - `relations`: contains an *object* with the sentence relations: 
      + 'subject'
      + 'adverb'
      + 'action'
      + 'object'
      + 'when'
      + 'location'
      + 'value'
  - `sentiment`: contains an *number* being `-5` most negative , `0` neutral and `+5` most positive.

The most important attribute of *state* is `action` which is a *object* containing:
  - 
  