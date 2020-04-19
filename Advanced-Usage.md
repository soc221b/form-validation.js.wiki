# Custom Message

You can return anything from rule methods, which also means you have full control of the `$messages`.

For example, you can return the following values to determine the `$messages` is error or not:

```javascript
const minlength = length => ({ value }) => {
  if (value.length < length) {
    return [`error`, `Must be at least ${length} characters long.`]
  }
}
const tooWeak = ({value}) => {
  if (value.length < 20){
    return [`warning`, `Should use more characters.`]
  }
}

const form = {
  password: '123'
}

const schema = VerifyJs.createSchema({
  password: {
    $rule: [
      minLength(6),
      tooWeak
    ]
  }
})

schema.$verify(target, () => {
  console.log(schema.password.$messages)
})
/*
[
  [`error`, `Must be at least 6 characters long.`], 
  [`warning`, `Should use more characters.`]
]
*/
```

# Scope

Every `$rule` function, `$normalizer` and `$if` will be bind to the target data.

```javascript
const sameAs = anotherPath => function ({ value, params }) {
  const anotherValue = anotherPath.reduce((another, key) => another[key], this)
  if (value !== anotherValue) {
    return `This value should be same as ${params.field}`
  }
}

const form = {
  password: '123',
  confirmPassword: '456',
}

const schema = VerifyJs.createSchema({
  confirmPassword: {
    $params: {
      field: 'Password'
    },
    $rule: sameAs('password')
  }
})

schema.$verify(form)
```