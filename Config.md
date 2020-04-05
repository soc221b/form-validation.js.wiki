# Global Config

The following is all config list(and its default values).

```
VerifierJs.config({
  verifyOnBound: false,
  verifyOnUpdated: true,
  bailOnMessageOccurs: true
})
```

# Local Config

You can override default config for any schema.

```
VerifierJs.createSchema({
  $config: {
    verifyOnBound: false,
    verifyOnUpdated: true,
    bailOnMessageOccurs: true
  }
})
