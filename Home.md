The most customisable verification framework for JavaScript.

# Feature

🎯 Intuitive APIs.

⌚️ Asynchronous Rules Support.

🌐 Full-custom Message Support.

💪 Written in TypeScript.

📦 Self Sufficient.

# Getting Started

```javascript
// custom rules
const startWithALetter = ({ value, key, path, param }) => {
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
schema.$hasMessage // true
schema.$message // ['Must start with a letter.']
```