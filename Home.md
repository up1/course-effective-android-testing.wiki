Welcome to the course-effective-android-testing wiki!

https://goo.gl/RnTYJ4

### Issue 1  :: Build.gradle
```
    androidTestImplementation('com.android.support.test.espresso:espresso-core:3.0.2') {
        exclude group: 'com.android.support', module: 'support-annotations'
    }
    androidTestImplementation('com.android.support.test:runner:1.0.2') {
        exclude group: 'com.android.support', module: 'support-annotations'
    }
```