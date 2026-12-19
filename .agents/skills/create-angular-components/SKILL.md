---
name: create-angular-components
description: Rules for creating Angular components.
---

## Do not create test file

```src/app/shared/components/microphone```

### Incorrect ❌

```src/app/shared/components/microphone/microphone.scss```
```src/app/shared/components/microphone/microphone.component.html```
```src/app/shared/components/microphone/microphone.component.ts```
```src/app/shared/components/microphone/microphone.component.spec.ts```

### Correct ✅

```src/app/shared/components/microphone/microphone.scss```
```src/app/shared/components/microphone/microphone.component.html```
```src/app/shared/components/microphone/microphone.component.ts```

## Use scss file, dont use css file

### Incorrect ❌

```src/app/shared/components/microphone/microphone.css```
```src/app/shared/components/microphone/microphone.component.html```
```src/app/shared/components/microphone/microphone.component.ts```

### Correct ✅

```src/app/shared/components/microphone/microphone.scss```
```src/app/shared/components/microphone/microphone.component.html```
```src/app/shared/components/microphone/microphone.component.ts```

## Use an enum in a separate file under models/ instead of inline union types

Prefer `enum` over inline string literal union types, and define each enum in its own file under `models/`. This rule applies to both components and services.

### Incorrect ❌

```src/app/shared/services/microphone.service.ts```

```ts
export type MicrophoneState = 'idle' | 'listening' | 'processing'

export class MicrophoneService implements OnDestroy {
    ...
}
```

### Correct ✅

```src/app/shared/models/microphone-state.ts```

```ts
export enum MicrophoneState {
    IDLE = 'idle',
    LISTENING = 'listening',
    PROCESSING = 'processing',
}
```

```src/app/shared/services/microphone.service.ts```

```ts
export class MicrophoneService implements OnDestroy {
    ...
}
```