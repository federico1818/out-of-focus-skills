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