# Structure

Verification schema is as same as the structure of data which you verify for.

## Basic

```javascript
const data = 'hello world'

const schema = VerifyJs.createSchema({}) // schema for data
```

## Array

```javascript
const data = [
  'hello'
  'world'
]

const schema = VerifyJs.createSchema({ // schema for data
  $iter: {}, // schema for data[?] (i.e., data[0] and data[1])
  0: {} // schema for data[0]
  1: {} // schema for data[1]
})
```

## Object

```javascript
const data = {
  hello: 'world'
  world: 'hello'
}

const schema = VerifyJs.createSchema({ // schema for data
  $iter: {}, // schema for data.? (i.e., data.hello and data.world)
  hello: {} // schema for data.hello
  world: {} // schema for data.world
})
```

## Nesting Example

```javascript
const form = {
  whitelist: [
    {
      ip: '1.2.3.4',
    }
  ]
}

const schema = VerifyJs.createSchema({
  $iter: {}, // form.?
  whitelist: { // form.whitelist
    $iter: {}, // form.whitelist[?]
    0: { // form.whitelist[0]
      $iter: {}, // form.whitelist[0].?
      ip: {}, // form.whitelist[0].ip
    }
  }
})
```

# Rule

`$rule: function ({ value: any, path: Array<string>, params: Object }): any`

`$rule: Array<function ({ value: any, path: Array<string>, params: Object }): any>`

Except for the `undefined`, Anything is returned from rule methods that will be passed to the [`getMessages`](/iendeavor/verifier.js/wiki/Instance#Getters) getter.

```javascript
const minlength => length => ({ value }) => {
  if (value.length < length) {
    return `Must be at least ${length} characters long.`
  }
}
const startWithALetter = ({value}) => {
  if (/^[a-zA-Z]/.test(value) === false) {
    return `Must start with a letter.`
  }
}

const form = {
  password: '123'
}

const schema = VerifyJs.createSchema({
  password: {
    $rule: [
      minLength(6),
      startWithALetter
    ]
  }
})
```


# Normalize

`$normalize: function ({ value: any, path: Array<string>, params: Object }): any`

Using normalize to modify the value before verify it.

```javascript
const form = {
  account: '  123'
}

const schema = VerifyJs.createSchema({
  account: {
    $normalize: function ({ value }) {
      return value.trim()
    }
  }
})
```

# Params

`$params: Object`

Sometimes you may need to pass something to rule methods to override default behavior.

```javascript
const minlength => length => ({ value, params }) => {
  const language = params.messageLanguage || currentLanguage

  if (value.length < length) {
    return translate(`Must be at least {length} characters long.`, { language, length })
  }
}

const form = {
  password: '123',
}

const schema = VerifyJs.createSchema({
  password: {
    $params: {
      messageLanguage: 'en-US'
    },
    $rule: [
      minLength(6)
    ]
  }
})
```
