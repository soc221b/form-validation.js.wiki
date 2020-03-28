# Schema

## Structure

Verification schema is as same as the structure of data you verify for.

```javascript
const target = 'plain string'

const schema = VerifyJs.createSchema({
  $rule: [
    // rules for the target string
  ]
})

schema.$verifySync(target)
```

```javascript
const target = {
  root: {
    nested: {
      leaf: [
        'value1',
        'value2'
      ]
    }
  }
}

const schema = VerifyJs.createSchema({
  $rule: [
    // rules for the target object
  ],
  $iter: {
    $rule: [
      // rules for all elements of target
    ]
  },
  root: {
    $rule: [
      // rules for the root object
    ],
    nested: {
      $rule: [
        // rules for the nested object
      ],
      leaf: {
        $rule: [
          // rules for the leaf array
        ],
        $iter: {
          $rule: [
            // rules for all leaf's elements
          ]
        },
        1: {
          $rule: [
            // rules for second element of the leaf
          ]
        }
      }
    }
  }
})

schema.$verifySync(target)
```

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
