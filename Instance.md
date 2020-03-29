# Instance

## Instance Methods

- `$verify()`
- `$verifySync()`
- `$reset()`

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

const result = schema.$verifySync(target) // verify entire form
result.password.$reset() // reset the password
```

## Instance Getters

- $errors()
- $hasError()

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

const result = schema.$verifySync(target)

result.password.$errors() // ['Must be at least 6 characters long.', 'Must start with a letter.']
result.password.$hasError() // true
```
