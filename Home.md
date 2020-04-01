# Getting Started

```javascript
// custom rules
const minlength => length => ({ value }) => {
  if (value.length < length) {
    return `Must be at least ${length} characters long.`
  }
}
const startWithALetter = ({ value }) => {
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

const result = schema.$verifySync(form)
result.$hasMessage() // true
result.$getMessages() // ['Must be at least 6 characters long.', 'Must start with a letter.']
```