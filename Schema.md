# Structure

Everything is pretty intuitive and reasonable, verification schema is as same as the structure of data which you verify for.

## Non-Array, Non-Object

```javascript
const password = '123'

const schema = VerifyJs.createSchema({
  $rule: () => {} // for password
})
```

## Array

```javascript
const passwords = [
  '123'
  '456'
]

const schema = VerifyJs.createSchema({
  $rule: () => {}, // for passwords
  $iter: {
    $rule: () => {} // for passwords[?]
  },
  0: {
    $rule: () => {} // for passwords[0]
  }
})
```

## Object

```javascript
const form = {
  password: '123'
}

const schema = VerifyJs.createSchema({
  $rule: () => {}, // for form
  $iter: {
    $rule: () => {} // for form.?
  },
  password: {
    $rule: () => {} // for form.password
  }
})
```

## Full example

```javascript
const form = {
  whitelist: [
    {
      remark: 'google',
      ip: [
        '8.8.8.8'
      ]
    }
  ]
}

const schema = VerifyJs.createSchema({
  whitelist: {
    0: {
      $rule: requiredField('ip'),
      remark: {
        $rule: maxLength(256)
      },
      ip: {
        $rule: minLength(1),
        $iter: {
          $rule: ipAddress,
        },
      }
    }
  }
})
```

# Rule

`$rule: function ({ value: any, key: string, path: Array<string>, param: Object }): any`

`$rule: Array<function ({ value: any, key: string, path: Array<string>, param: Object }): any>`

Except for the `undefined`, Anything is returned from rule methods that will be passed to the [`getMessages`](/iendeavor/verifier.js/wiki/instance#getters) getter.

```javascript
const minlength = length => ({ value }) => {
  if (value.length < length) {
    return `Must be at least ${length} characters long.`
  }
}

const form = {
  password: '123'
}

const schema = VerifyJs.createSchema({
  password: {
    $rule: [
      minLength(6)
    ]
  }
})
```


# Normalizer

`$normalizer: function ({ value: any, key: string, path: Array<string>, param: Object }): any`

The value will be normalized before verification.

```javascript
const minlength = length => ({ value }) => {
  if (value.length < length) {
    return `Must be at least ${length} characters long.`
  }
}

const form = {
  password: '123   '
}

const schema = VerifyJs.createSchema({
  password: {
    $rule: minLength(6),
    $normalizer: ({ value }) => value.trim()
  }
})
```

# Param

`$param: Object`

You may need to pass something to rule methods or others to override default behavior.

```javascript
const minlength = length => ({ value, param}) => {
  const language = param.language || currentLanguage

  if (value.length < length) {
    return translate(`Must be at least {length} characters long.`, { length, language })
  }
}

const form = {
  password: '123',
}

const schema = VerifyJs.createSchema({
  password: {
    $param: {
      language: 'en-US'
    },
    $rule: minLength(6)
  }
})
```

# If

`$if: function ({ value: any, key: string, path: Array<string>, param: Object }): boolean`

For example, this feature would be useful if your field has dynamic structure.

```javascript
const form1 = {
  ip: [
    '8.8.8.8'
  ]
}

const form2 = {
  ip: '8.8.8.8'
}

const schema = VerifyJs.createSchema({
  ip: [
    {
      $if: ({ value }) => Array.isArray(value),
      $rule: minLength(1),
      $iter: {
        $rule: ipAddress
      }
    },
    {
      // else
      $rule: ipAddress
    ]
  ]
})
```

# Config

`$config`: see [Local Config](/iendeavor/verifier.js/wiki/config#local-config)