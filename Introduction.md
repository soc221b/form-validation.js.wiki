# Getting Started

```javascript
const data = 'hello world'

const schema = VerifyJS.createSchema({
  $rule: function (value) {
    return value === 'hello world'
  }
})

const result = schema.$verifySync(data)

result.$hasError // false
```