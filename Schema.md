# Structure

Everything is pretty intuitive and reasonable, verification schema is as same as the structure of data which you verify for.

```javascript
const form = {
  whitelist: [
    {
      ip: '1.2.3.4',
    }
  ]
}

const schema = VerifyJs.createSchema({
  $rule: [], // for form
  $normalizer: function () {},
  $param: {},
  $iter: {},
  whitelist: {
    $rule: [], // for form.whitelist
    $normalizer: function () {},
    $param: {},
    $iter: {
      $rule: [], // for form.whitelist[?]
      $normalizer: function () {},
      $param: {},
    },
    0: {
      $rule: [], // for form.whitelist[0]
      $normalizer: function () {},
      $param: {},
      $iter: {
        $rule: [], // for form.whitelist[0].?
        $normalizer: function () {},
        $param: {},
      },
      ip: {
        $rule: [], // for form.whitelist[0].ip
        $normalizer: function () {},
        $param: {},
      },
    }
  }
})
```

```javascript
const data = [
  'hello'
  'world'
]

const schema = VerifyJs.createSchema({
  $rule: [], // for data
  $normalizer: function () {},
  $param: {},
  $iter: {
    $rule: [], // for data[?]
    $normalizer: function () {},
    $param: {}
  },
  0: {
    $rule: [], // for data[0]
    $normalizer: function () {},
    $param: {}
  },
  1: {
    $rule: [], // for data[1]
    $normalizer: function () {},
    $param: {}
  }
})
```

```javascript
const data = 'hello world'

const schema = VerifyJs.createSchema({
  $rule: [], // for data
  $normalizer: function () {},
  $param: {}
})
```

# Rule

`$rule: function ({ value: any, key: string, path: Array<string>, param: Object }): any`

`$rule: Array<function ({ value: any, key: string, path: Array<string>, param: Object }): any>`

Except for the `undefined`, Anything is returned from rule methods that will be passed to the [`getMessages`](/iendeavor/verifier.js/wiki/Instance#Getters) getter.

```javascript
const minlength => length => ({ value }) => {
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
const minlength => length => ({ value, param}) => {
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
