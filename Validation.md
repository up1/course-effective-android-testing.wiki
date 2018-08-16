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

### 2. Create new Validation class
```
public class Validation {

    public boolean isEmpty(String input) {
        return input == null ||
                input.trim().length() == 0;
    }

}
```