# Default Config

The following is all configs(and its default values).

```javascript
VerifierJs.config({
  verifyOnBound: false,
  verifyOnUpdated: true
})
```

# Global Config

You can use second parameter to set Schema-scoped config.

```javascript
VerifierJs.createSchema({}, {
  config: {
    verifyOnBound: false,
    verifyOnUpdated: true
  }
})
```

# Local Config

You can even override global config for any partial schema.

```javascript
VerifierJs.createSchema({
  $config: {
    verifyOnBound: false,
    verifyOnUpdated: true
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

For example, this feature would be useful for dynamic validation.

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
