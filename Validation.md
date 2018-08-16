### 1. Validate input

```
if(TextUtils.isEmpty(email)) {
    edtEmail.setError("Invalid email");
    return;
}

if(TextUtils.isEmpty(password)) {
    edtPassword.setError("Invalid password");
    return;
}
```