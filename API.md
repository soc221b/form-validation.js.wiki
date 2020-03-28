# Schema

## Schema Structure

Verification schema is as same as the structure of data you verify for.

### Plain Object

```javascript
const data = 'hello world'

const schema = VerifyJs.createSchema({}) // schema for data
```

### Array

```javascript
const data = [
  'hello world'
]

const schema = VerifyJs.createSchema({ // schema for data
  $iter: {}, // schema for data[?]
  0: {} // schema for data[0]
})
```

### Object

```javascript
const data = {
  hello: 'world'
}

const schema = VerifyJs.createSchema({ // schema for data
  $iter: {}, // schema for data.?
  hello: {} // schema for data.hello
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
  $iter: {}, // schema for data.?
  nested: { // schema for data.nested
    $iter: {}, // schema for data.nested[?]
    0: { // schema for data.nested[0]
      $iter: {}, // schema for data.nested[0].?
      hello: {}, // schema for data.nested[0].hello
    }
  }
})
```

## Schema Rule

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

# Instance

## Instance Methods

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
