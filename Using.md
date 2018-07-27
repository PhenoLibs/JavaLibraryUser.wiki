
To use Java Library Java Library User did three things.

## Got `.jar` File
Got `javalib.jar` so that it was stored on the local filesystem: cloned the project and then built it. `javalib.jar` was in `javalib/build/libs/`.

## Imported
1. Selected &ldquo;File&rdquo; | &ldquo;New&rdquo; | &ldquo;New Module...&rdquo;.
2. &ldquo;New Module&rdquo;: Selected &ldquo;Import .JAR/.AAR Package&rdquo;.
3. &ldquo;File name:&rdquo; Browsed to the file gotten in the previous step.
4. &ldquo;Subproject name:&rdquo; Left `javalib` filled in.

## Added Dependency
1. Selected &ldquo;File&rdquo; | &ldquo;Project Structure...&rdquo; | &ldquo;app&rdquo; | &ldquo;Depencencies&rdquo;.
2. Selected &ldquo;+&rdquo; | &ldquo;3 Module Dependency&rdquo;.
3. Selected the subproject name designated in step four, above (i.e., &ldquo;:javalib&rdquo;).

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
