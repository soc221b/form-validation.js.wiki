# Getting Started

```javascript
const form = {
  account: 'hello world'
}

const schema = VerifyJS.createSchema({
  field: {
    $rule: [
      function custom (value) {
        return value === 'hello world'
      }
    ]
  }
})

const result = schema.$verifySync(form)

result.$hasError // false
```