The most customizable verification framework for JavaScript.

# Feature

Intuitive APIs. 🎯

Asynchronous Rules Support.

Type Annotation Support. 💡

Full-custom Message Support.

Written in TypeScript. 💪

Self Sufficient.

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
    $rule: minlength(6)
  }
})

schema.$verify(form, () => {
  console.log(schema.$hasMessage)
  console.log(schema.$messages)
})

// > true
// > ['Must be at least 6 characters long.']
```

# No Built-in Rules

Even though the `required` is a very common rule method, sometimes you still need to re-write it.

For example, if you want to introduce internationalization:

```javascript
const required = ({ value, params }) => {
  const isError = (
    (value === void 0) ||
    (value === null) ||
    (value === '') ||
    (Object.prototype.toString.call(value) === '[object Object]' && Object.keys(value).length === 0) ||
    (Object.prototype.toString.call(value) === '[object Array]' && value.length === 0)
  )

  if (isError) {
    const language = params.language || currentLanguage
    return translate(`This field is required.`, { language })
  }
}

const form = {
  password: '123',
}

const schema = VerifyJs.createSchema({
  password: {
    $params: {
      language: 'en-US'
    },
    $rule: required
  }
})
```
