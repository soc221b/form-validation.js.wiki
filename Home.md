The most customizable verification framework for JavaScript.

# Feature

🎯 Intuitive APIs.

⌚️ Asynchronous Rules Support.

🌐 Full-custom Message Support.

💪 Written in TypeScript.

📦 Self Sufficient.

# Getting Started

```javascript
// custom rules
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
      minlength(6)
    ]
  }
})

schema.$verifySync(form)
schema.$hasMessage // true
schema.$message // ['Must be at least 6 characters long.']
```