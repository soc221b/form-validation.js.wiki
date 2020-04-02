# Methods

- `$verify()`
- `$verifySync()`
- `$reset()`

```javascript
const minlength => length => value => {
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

const result = schema.$verifySync(form) // verify entire form
result.password.$reset() // reset the password's status
```

# Getters

- $getMessages()
- $hasMessage()
- $hasVerified()
- $isPending()

```javascript
// custom rule functions
const minlength => length => value => {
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

const result = schema.$verifySync(form)

result.password.$getMessages() // [`Must be at least 6 characters long.`]
result.password.$hasMessage() // true
```
