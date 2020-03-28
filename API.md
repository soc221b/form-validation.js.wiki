# Schema

## Rule

Rule methods will be called with all information you might need.

```javascript
const custom = (value: any, path: Array<string>): boolean {
  return true
}
```

E.g., you want to verify a element in a nested object:

```javascript
// custom rule functions
const required = () => value => {
  return typeof value !== 'undefined'
}
const isStringStartsWith = subString => value => {
  return value.startsWith(subString)
}
const isNthElement = nth => (value, path) => {
  return path[path.length - 1] === nth
}
const isNestedIn = partPath => (value, path) => {
  return partPath.every((p, index) => p === path[index])
}

const target = {
  root: {
    nested: [
      'value1'
    ]
  }
}

const schema = VerifyJs.createSchema({
  root: {
    nested: {
      $iter: {
        $rule: [
          required(),
          isStringStarsWith('value'),
          isNthElement(0),
          isNestedIn(['root', 'nested'])
        ]
      }
    }
  }
})
```

## Structure

Verification schema is as same as the structure of data you verify for.

### Plain Object

```javascript
const data = 'hello world'

const schema = VerifyJs.createSchema({}) // for data
```

### Array

```javascript
const data = [
  'hello world'
]

const schema = VerifyJs.createSchema({ // for data
  $iter: {}, // for data[?]
  0: {} // for data[0]
})
```

### Object

```javascript
const data = {
  hello: 'world'
}

const schema = VerifyJs.createSchema({ // for data
  $iter: {}, // for data.?
  hello: {} // for data.hello
})
```

### Full Example

```javascript
const data = {
  nested: [
    {
      hello: 'world',
    }
  ]
}

const schema = VerifyJs.createSchema({
  $iter: {}, // for data.?
  nested: { // for data.nested
    $iter: {}, // for data.nested[?]
    0: { // for data.nested[0]
      $iter: {}, // for data.nested[0].?
      hello: {}, // for data.nested[0].hello
    }
  }
})
```

# Instance

## Methods

- `$verify()`
- `$verifySync()`
- `$reset()`

```javascript
const target = [
  'value1',
  'value2'
]

const schema = VerifyJs.createSchema({
  $iter: {
    $rule: [
      required(),
      isStringStarsWith('value'),
      isNthElement(0),
      isNestedIn(['root', 'nested'])
    ]
  }
})

const result = schema.$verifySync(target) // verify the array array
result[1].$reset() // reset first element
result.$iter.$verifySync() // re-verify all elements again
```
