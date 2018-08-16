Welcome to the course-effective-android-testing wiki!

https://goo.gl/RnTYJ4

### Issue 1  :: build.gradle
```
    androidTestImplementation('com.android.support.test.espresso:espresso-core:3.0.2') {
        exclude group: 'com.android.support', module: 'support-annotations'
    }
    androidTestImplementation('com.android.support.test:runner:1.0.2') {
        exclude group: 'com.android.support', module: 'support-annotations'
    }
```

### Issue 2 :: JAVA_HOME
```
For Windows
$set JAVA_HOME=<path of JAVA>
```

### Issue 3 :: Espresso Rules (build.gradle)

```
androidTestImplementation 'com.android.support.test:rules:1.0.2'
```

### Issue 4 :: Code Coverage (build.gradle)

**Enable code coverage**
```
buildTypes {

        debug {
            testCoverageEnabled true
        }
```

**Aggregate data from Unit test and AndroidTest**
```
apply plugin: 'jacoco'

jacoco {
    toolVersion = "0.8.1"
}

task jacocoTestReport(type: JacocoReport, dependsOn: ['testDebugUnitTest', 'createDebugCoverageReport']) {

    reports {
        xml.enabled = true
        html.enabled = true
    }

    def fileFilter = [ '**/R.class', '**/R$*.class', '**/BuildConfig.*', '**/Manifest*.*', '**/*Test*.*', 'android/**/*.*' ]
    def debugTree = fileTree(dir: "$project.buildDir/tmp/kotlin-classes/debug", excludes: fileFilter)
    def mainSrc = "$project.projectDir/src/main/java"

    sourceDirectories = files([mainSrc])
    classDirectories = files([debugTree])
    executionData = fileTree(dir: project.buildDir, includes: [
            'jacoco/testDebugUnitTest.exec', 'outputs/code-coverage/connected/*coverage.ec'
    ])
}
```

### Issue 5 :: Code to handle onLogin()
```
public void onSubmit(View view) {
        EditText edtEmail = findViewById(R.id.edtEmail);
        EditText edtPassword = findViewById(R.id.edtPassword);
        String email = edtEmail.getText().toString();
        String password = edtPassword.getText().toString();

        Intent intent = new Intent(this, ResultActivity.class);

        if("somkiat@gmail.com".equals(email) &&
           "12345".equals(password)) {
            intent.putExtra("result", "Success");
        } else {
            intent.putExtra("result", "BAD");
        }

        startActivity(intent);
}
```
