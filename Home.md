# Todo

- validation context
- async
- readme
- reset
- custom hasError? https://github.com/vuelidate/vuelidate/issues/315
- Add DFS/BFS method for custom functions (e.g., custom validation strategy)
- should we need to pass parameters from rule to error message?
- highlight feature: low learning curve
- bind target
- getter: to allow everything can be used as nesting structure
```
  Object: $get (object, key) { return object[key] }
  Array: $get (object, key) { return object[key] }
  Map: $get (object, key) { return object.get(key) }
  WeakMap: $get (object, key) { return object.get(key) }
  Moment: $get (object, key) { return object[key]() }
  ...
```
