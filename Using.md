
To use Java Library Java Library User did three things.

## Project `build.gradle` File
Found the `allprojects` object.  Inside of it found the `repositories` object.  Added
```javascript
maven { url "https://dl.bintray.com/pheno-apps/pheno-apps-java-client-library" }
```
to `repositories`.

## Module `build.gradle` File
Found the `dependencies` object.  Added
```javascript
implementation 'org.phenoapps:javalib:1.0.2'
```
to `dependencies`.

## Edited `AndroidManifest.xml`
Added the following elements to `app/src/main/AndroidManifest.xml`:

```xml
<manifest . . .>
    .
    .
    .
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.INTERNET"               />
    .
    .
    .
</manifest>
```
