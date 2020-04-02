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

- `$getMessages()` return null or array that contains all messages returned by rule methods.
- `$hasMessage()` return boolean, whether rule methods returned anything or not.
- `$hasVerified()` return boolean, whether the $verify or $verifySync is called.
- `$isPending()` return boolean, whether any async rule method waiting for response.
- `$getParam()` return object, the $param defined in schema.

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
