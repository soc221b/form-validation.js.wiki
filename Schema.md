# Structure

## Definition

`VerifierJs.createSchema(schema: Schema)`

```typescript
type Schema = Partial<{
  $rule: Rule // see Rule section
  $normalizer: Normalizer // see Normalizer section
  $if: If // see If section
  $params: Object // see Params section
}> | {
  [key: string]: Schema | Array<Schema>
}
```

Everything is pretty intuitive and reasonable, verification schema is as same as the structure of data which you verify for.

## Example

```javascript
const password = '123'

const schema = VerifyJs.createSchema(
  { // for password
    $rule: () => {},
  }
)
```

```javascript
const passwords = [
  '123'
  '456'
]

const schema = VerifyJs.createSchema(
  { // for passwords
    $rule: () => {},
    $iter: { // for passwords[?]
      $rule: () => {},
    },
    0: { // for passwords[0]
      $rule: () => {},
    }
  }
)
```

```javascript
const form = {
  password: '123'
}

const schema = VerifyJs.createSchema(
  { // for form
    $rule: () => {},
    $iter: { // for form.?
      $rule: () => {},
    },
    password: { // for form.password
      $rule: () => {},
    }
  }
)
```

# Rule

## Definition

`$rule: Rule`

```typescript
type Param = { value?: any, key?: string, path?: Array<string>, target?: any, params?: Object }
type FunctionRule = ({ value, key, path, target, params }: Param) => any
type ArrayRule = Array<FunctionRule>
type ObjectRule = { $bail: Rule } | { $series: Rule } | { $parallel: Rule }
type Rule = FunctionRule | ArrayRule | ObjectRule
```

Except for the `undefined`, Anything is returned from rule methods that will be passed to the [`$messages`](/iendeavor/verifier.js/wiki/instance#getters) getter.

## Example

```javascript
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
      minLength(6)
    ]
  }
})
```

# Normalizer

## Definition

`$normalizer: Normalizer`

```typescript
type Param = { value?: any, key?: string, path?: Array<string>, target?: any, params?: Object }
type Normalizer = ({ value, key, path, target, params }: Param) => any
```
The value will be normalized before verification.

## Example

```javascript
const minlength = length => ({ value }) => {
  if (value.length < length) {
    return `Must be at least ${length} characters long.`
  }
}

const form = {
  password: '123   '
}

const schema = VerifyJs.createSchema({
  password: {
    $rule: minLength(6), // without normalizer, the `$messages` getter returns []
    $normalizer: ({ value }) => value.trim() // with normalizer, the `$messages` getter returns ['Must be at least 6 characters long.']
  }
})
```

# Params

## Definition

`$params: Object`

## Example

You may need to pass something to the rule methods or others to override default behavior.

```javascript
const minlength = length => ({ value, params }) => {
  const language = params.language || currentLanguage

  if (value.length < length) {
    return translate(`Must be at least {length} characters long.`, { length, language })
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
    $rule: minLength(6)
  }
})
```

# If

## Definition

`$if: If`

```typescript
type Param = { value?: any, key?: string, path?: Array<string>, target?: any, params?: Object }
type If = ({ value, key, path, target, params }: Param) => boolean
```

## Example

For example, this feature would be useful if your form is dynamic structure.

```javascript
const form1 = {
  ip: [
    '8.8.8.8'
  ]
}

const form2 = {
  ip: '8.8.8.8'
}

const schema = VerifyJs.createSchema({
  ip: [
    {
      // if
      $if: ({ value }) => Array.isArray(value),
      $rule: minLength(1),
      $iter: {
        $rule: ipAddress
      }
    },
    {
      // else if
      $if: ({ value }) => typeof value === 'string',
      $rule: ipAddress
    },
    {
      // else
      $rule: alwaysError
    }
  ]
})
```
