# Custom Message

You can return anything from rule method, which means you can pass any information from it to do more things.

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

schema.$verifySync(target)
schema.password.$getMessages()
/*
[
  [`error`, `Must be at least 6 characters long.`], 
  [`warning`, `Should use more characters.`]
]
*/
```