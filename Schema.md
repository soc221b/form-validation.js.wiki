# Structure

Verification schema is as same as the structure of data you verify for.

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

Everything you throw from rule methods will be passed to the [`errors`](#instance-getters) getter.

```javascript
const customRule = (value: any, path: Array<string>): Error | undefined {
  if (value === 'invalid') {
    throw Error('something went error')
  }
}
```

```javascript
// custom rule functions
const minlength => length => value => {
  if (value.length < length) {
    throw Error(`Must be at least ${length} characters long.`)
  }
}
const startWithALetter = value => {
  if (/^[a-zA-Z]/.test(value) === false) {
    throw Error('Must start with a letter.')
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

Using normalize to modify the value before verify it.

```javascript
const form = {
  account: '  123'
}

const schema = VerifyJs.createSchema({
  account: {
    $normalize: function (value) {
      return value.trim()
    }
  }
})
```

# Params

This feature would be very useful when you have several rules that are common, e.g., give more information to users.

```javascript
const form = {
  account: '123'
  password: '123'
}

// custom rule functions
const canLogin => (value, params) => {
  if (params.isStrict) {
    throw Error(`The account or password is wrong.`)
  } else {
    throw Error(`The password is wrong.`)
  }
}

const form = {
  account: 'existed',
  password: 'wrong password'
}

const schema = VerifyJs.createSchema({
  $params: {
    isStrict: true,
  },
  $rule: [
    canLogin
  ],
  account: {},
  password: {}
})
```
