# Default Config

The following is all configs(and its default values).

```javascript
VerifierJs.config({
  verifyOnBound: false,
  verifyOnUpdated: true,
  bailOnMessageOccurs: true
})
```

# Global Config

You can use second parameter to set Schema-scoped config.

```javascript
VerifierJs.createSchema({}, {
  config: {
    verifyOnBound: false,
    verifyOnUpdated: true,
    bailOnMessageOccurs: true
  }
})
```

# Local Config

You can even override global config for any partial schema.

```javascript
VerifierJs.createSchema({
  $config: {
    verifyOnBound: false,
    verifyOnUpdated: true,
    bailOnMessageOccurs: true
  }
})
```
