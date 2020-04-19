# Methods

- `$verify(target: any): Promise` or `$verify(target: any, callback: (instance: instance) => void): void`
- `$verifySync(target: any): instance`
- `$reset(): void`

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

schema.$verifySync(form) // verify entire form
schema.password.$reset() // reset the password
```

# Getters

- `$messages: Array<any>` all messages returned by rule methods.
- `$hasMessage: Boolean` whether rule methods returned anything or not.
- `$hasVerified: Boolean` whether the $verify or $verifySync is called.
- `$isPending: Boolean` whether any async rule method waiting for response.
- `$params: Object` the $params defined in schema.
- `$iter: Array<any>`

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

schema.$verifySync(form)
schema.password.$messages // [`Must be at least 6 characters long.`]
schema.password.$hasMessage // true
```
