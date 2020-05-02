# Methods

- `$validate(target: any): Promise` or `$validate(target: any, callback: (instance: instance) => void): void`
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

const schema = FormValidation.createSchema({
  password: {
    $rule: [
      minLength(6)
    ]
  }
})

schema.$validate(form, () => {
  schema.password.$reset() // reset the password
) // validate entire form
```

# Getters

- `$messages: Array<any>` all messages returned by rule methods.
- `$hasMessage: Boolean` whether rule methods returned anything or not.
- `$hasValidated: Boolean` whether the $validate is called.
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

const schema = FormValidation.createSchema({
  password: {
    $rule: [
      minLength(6)
    ]
  }
})

schema.$validate(form, () => {
  console.log(schema.password.$messages)
  console.log(schema.password.$hasMessage)
})

// > [`Must be at least 6 characters long.`]
// > true
```
