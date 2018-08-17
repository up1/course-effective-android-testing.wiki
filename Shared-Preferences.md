### 1. Create file SharedPreferencesUser.java in folder /app/src/main/java
```
public class SharedPreferencesUser {

    private final SharedPreferences preferences;

    public SharedPreferencesUser(Context context) {
        preferences = context.getSharedPreferences("user.xml", Context.MODE_PRIVATE);
    }

    public boolean get(String id) {
        return preferences.getBoolean(id, false);
    }

    public void loggedIn(String id) {
        SharedPreferences.Editor editor = preferences.edit();
        editor.putBoolean(id, true);
        editor.apply();
    }

}
```

### 2. Add data into SharedPreference after logged in success (MainActivity.java)

```
SharedPreferencesUser user = new SharedPreferencesUser(this);
user.loggedIn("user");
```

### 3. Check data from SharedPreference in ResultActivity.java
```
public class ResultActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_result);

        TextView txtResult = findViewById(R.id.txtResult);

        if(isLoggedIn()) {
            Intent intent = getIntent();
            txtResult.setText(intent.getStringExtra("result"));
        } else {
            txtResult.setText("HACK !!");
        }
    }

    private boolean isLoggedIn() {
        SharedPreferencesUser user = new SharedPreferencesUser(this);
        return user.get("user");
    }
}
```

