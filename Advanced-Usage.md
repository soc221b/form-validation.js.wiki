# Custom Message

Since that you can return anything from rule method, you can return additional information from it.

For example, you can return the following values to determine the message is error or not:

```javascript
const minlength => length => ({ value }) => {
  if (value.length < length) {
    return [`error`, `Must be at least ${length} characters long.`]
  }
}
const tooWeak = ({value}) => {
  if (value.length < 20){
    return [`warning`, `Should use more characters.`]
  }
}

const form = {
  password: '123'
}

const schema = VerifyJs.createSchema({
  password: {
    $rule: [
      minLength(6),
      tooWeak
    ]
  }
})

const result = schema.$verifySync(target)

result.password.$getMessages()
/*
[
  [`error`, `Must be at least 6 characters long.`], 
  [`warning`, `Should use more characters.`]
]
*/
```