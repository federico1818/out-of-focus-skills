---
name: create-typescript-classes
description: Rules for creating, editing or refactoring TypeScript classes.
---

## Use constructor parameter properties

- Applies to plain/core TypeScript classes (e.g., models, domain classes), not Angular components or services.
- Applies to `public`, `private`, `protected`, and `readonly` properties.

### Incorrect ❌

```ts
export class Player {
    public nickname: string
    public points: number

    constructor(nickname: string, points: number = 0) {
        this.nickname = nickname
        this.points = points
    }
}
```

### Correct ✅

```ts
export class Player {
    constructor(
        public nickname: string,
        public points: number = 0,
    ) {}
}
```
