# Structure

Everything is pretty intuitive and reasonable, verification schema is as same as the structure of data which you verify for.

## Non-Array, Non-Object

```javascript
const password = '123'

const schema = VerifyJs.createSchema({
  $rule: [], // for password
  $normalizer: function () {},
  $param: {}
})
```

## Array

```javascript
const passwords = [
  '123'
  '456'
]

const schema = VerifyJs.createSchema({
  $rule: [], // for passwords
  $normalizer: function () {},
  $param: {},
  $iter: {
    $rule: [], // for passwords[?]
    $normalizer: function () {},
    $param: {}
  },
  0: {
    $rule: [], // for passwords[0]
    $normalizer: function () {},
    $param: {}
  }
})
```

## Object

```javascript
const form = {
  password: '123'
}

const schema = VerifyJs.createSchema({
  $rule: [], // for form
  $normalizer: function () {},
  $param: {},
  $iter: {
    $rule: [], // for form.?
    $normalizer: function () {},
    $param: {}
  },
  password: {
    $rule: [], // for form.password
    $normalizer: function () {},
    $param: {}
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

Except for the `undefined`, Anything is returned from rule methods that will be passed to the [`getMessages`](/iendeavor/verifier.js/wiki/Instance#Getters) getter.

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

Using normalizer to modify the value before verify it.

```javascript
const form = {
  account: '  123'
}

const schema = VerifyJs.createSchema({
  account: {
    $normalizer: function ({ value }) {
      return value.trim()
    }
  }
})
```

# Param

`$param: Object`

Sometimes you may need to pass something to rule methods to override default behavior.

```javascript
const minlength = length => ({ value, param}) => {
  const language = param.messageLanguage || currentLanguage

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
      messageLanguage: 'en-US'
    },
    $rule: [
      minLength
    ]
  }
})
```

# ToStringOf

`$toStringOf: String | Function`

You can define `$toStringOf` explicitly in case you have multiple types of same field:

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/toString

```javascript
const form1 = {
  whitelist: [
    {
      remark: 'google',
      ip: [
        '8.8.8.8'
      ]
    }
  ]
}

const form2 = {
  whitelist: [
    '8.8.8.8'
  ]
}

const schema = VerifyJs.createSchema({
  whitelist: [
    {
      $toStringOf: '[object Object]',
      0: {
        $rule: requiredField('ip'),
        remark: {
          $rule: maxLength(256)
        },
        ip: {
          $rule: minLength(1),
          $iter: {
            $rule: ipAddress
          }
        }
      }
    },
    {
      // else
      $rule: minLength(1),
      $iter: {
        $rule: ipAddress
      }
    ]
  ]
})
```
