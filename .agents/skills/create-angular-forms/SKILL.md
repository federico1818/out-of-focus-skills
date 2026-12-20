---
name: create-angular-forms
description: Rules for creating, editing o refactoring Angular forms.
---

## Create a dedicated component for each form

### Incorrect ❌

`src/app/components/login-form/login-form.component.html`

```html
<main class="page">
    <h1>Login</h1>
    <div class="card">
        <form>
            ...
        </form>
    </div>
</main>
```

### Correct ✅

`src/app/components/login-form/login-form.component.html`

```html
<form>
    ...
</form>
```

`src/app/pages/login/login.component.html`

```html
<main class="page">
    <h1>Login</h1>
    <div class="card">
        <app-login-form (submitted)="onSubmit($event)" />
    </div>
</main>
```

## Always use Reactive Forms

### Incorrect ❌

```html
<input type="text" [formField]="loginForm.username" />
<input type="password" [formField]="loginForm.password" />
```

```ts
loginModel = signal({
    username: '',
    password: '',
});

loginForm = form(this.loginModel);
```

### Correct ✅

```html
<form class="form" [formGroup]="form" (ngSubmit)="onSubmit()">
    <input
        type="text"
        formControlName="username"
    />
    <input
        type="password"
        formControlName="password"
    />

    <button type="submit" [disabled]="form.invalid">
        Login
    </button>
</form>
```

```ts
protected readonly form = new FormGroup({
    username: new FormControl('', {
        nonNullable: true,
        validators: [
            Validators.required,
        ],
    }),
    password: new FormControl('', {
        nonNullable: true,
        validators: [
            Validators.required,
        ],
    })
})
```