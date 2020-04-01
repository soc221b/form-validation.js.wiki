# Getting Started

```javascript
// custom rules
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
      startWithALetter
    ]
  }
})

const result = schema.$verifySync(form)
result.$hasMessage() // true
result.$getMessages() // ['Must start with a letter.']
```