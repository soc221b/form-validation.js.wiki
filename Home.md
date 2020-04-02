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

schema.$verifySync(form)
schema.$hasMessage() // true
schema.$getMessages() // ['Must start with a letter.']
```