---
name: code-style
description: Use these rules when writing TypeScript code.
---

## Do not use semicolons at the end of a statement

### Incorrect ❌

```ts
public readonly name = signal('');
```

### Correct ✅

```ts
public readonly name = signal('')
```

## Use 4 spaces for indentation

### Incorrect ❌

```ts
  public readonly name = signal('')
```

### Correct ✅

```ts
    public readonly name = signal('')
```
