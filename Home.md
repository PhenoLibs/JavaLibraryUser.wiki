
Keep reading this page for an overview.  Jump to [Developing](Developing) to find out what you must do to further develop Java Library User.  Go to [Using](Using) to see how to use the Java Library.

Java Library User is a minimal Android Phone and Tablet app.  It is the scaffolding used to test a [Java Library](https://developer.android.com/studio/projects/android-library.html) called Java Library.  It consists of one class, an Activity named [`MainActivity`](https://github.com/PhenoLibs/JavaLibraryUser/blob/master/app/src/main/java/org/wheatgenetics/javalibraryuser/MainActivity.java), inside the package `org.wheatgenetics.javalibraryuser` inside the [module](https://developer.android.com/studio/projects/index.html#ApplicationModules) named `app`.

Java Library is the Java Library.  It consists of [comma-separated value](https://en.wikipedia.org/wiki/Comma-separated_values) classes ([`CsvReader`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/com/csvreader/CsvReader.java) and [`CsvWriter`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/com/csvreader/CsvWriter.java)), [`ChangeLog`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/org/wheatgenetics/changelog/ChangeLog.java), and utility classes ([`Utils`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/org/wheatgenetics/javalib/Utils.java), [`Dir`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/org/wheatgenetics/javalib/Dir.java), and [`CsvWriter`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/org/wheatgenetics/javalib/CsvWriter.java)).  `CsvReader` and `CsvWriter` are inside the package `com.csvreader`, `ChangeLog` is inside the package `org.wheatgenetics.changelog`, and `Utils`, `Dir`, and `CsvWriter` are inside the package `org.wheatgenetics.javalib`.

The app that imports Java Library and wants to work with `Dir` will likely have to make a resource change in `AndroidManifest.xml`.  The change is to add the following element to `app/src/main/AndroidManifest.xml`:

```xml
<manifest . . .>
    .
    .
    .
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    .
    .
    .
</manifest>
```
