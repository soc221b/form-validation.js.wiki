# Methods

- `$verify()`
- `$verifySync()`
- `$reset()`

```javascript
// custom rule functions
const minlength => length => value => {
  if (value.length < length) {
    return `Must be at least ${length} characters long.`
  }
}
const startWithALetter = value => {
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

const result = schema.$verifySync(target) // verify entire form
result.password.$reset() // reset the password's status
```

# Getters

- $getMessages()
- $hasMessage()
- $hasVerified()

```javascript
// custom rule functions
const minlength => length => value => {
  if (value.length < length) {
    return `Must be at least ${length} characters long.`
  }
}
const startWithALetter = value => {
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

const result = schema.$verifySync(target)

result.password.$getMessages() // [`Must be at least 6 characters long.`, `Must start with a letter.`]
result.password.$hasMessage() // true
```
