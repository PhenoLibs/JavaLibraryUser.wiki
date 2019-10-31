
Keep reading this page for an overview.  Jump to [Developing](Developing) to find out what you must do to further develop Java Library User.  Go to [Using](Using) to see how to use the Java Library.

### Scaffolding
Java Library User is a minimal Android Phone and Tablet app.  It is the scaffolding used to test a [Java Library](https://developer.android.com/studio/projects/android-library.html) called Java Library.  It consists of two classes, [`MainActivity`](https://github.com/PhenoLibs/JavaLibraryUser/blob/master/app/src/main/java/org/wheatgenetics/javalibraryuser/MainActivity.java) and [`WebViewActivity`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/app/src/main/java/org/wheatgenetics/javalibrarybuilder/WebViewActivity.java), inside the package `org.wheatgenetics.javalibraryuser` inside the [module](https://developer.android.com/studio/projects/index.html#ApplicationModules) named `app`.

### 1.  Overview and Utility Classes
Java Library is the Java Library.  It consists of utility classes ([`Utils`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/org/wheatgenetics/javalib/Utils.java), [`Dir`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/org/wheatgenetics/javalib/Dir.java), and [`CsvWriter`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/org/wheatgenetics/javalib/CsvWriter.java)), [`ChangeLog`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/org/wheatgenetics/changelog/ChangeLog.java), [comma-separated value](https://en.wikipedia.org/wiki/Comma-separated_values) classes ([`CsvReader`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/com/csvreader/CsvReader.java) and [`CsvWriter`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/com/csvreader/CsvWriter.java)), master-detail items, and a BrAPI client SDK.   `Utils`, `Dir`, and `CsvWriter` are inside the package `org.wheatgenetics.javalib`, `ChangeLog` is inside the package `org.wheatgenetics.changelog`, `CsvReader` and `CsvWriter` are inside the package `com.csvreader`, master-detail items are inside the package `org.wheatgenetics.javalib.mstrdtl`, and the BrAPI client SDK is inside the packages `io.swagger.client` and `org.wheatgenetics.brapi1_3`.

`CsvReader` and `CsvWriter` are from the [Java CSV Library](https://sourceforge.net/projects/javacsv/).  Documentation is available for [download](https://sourceforge.net/projects/javacsv/files/) or [online](http://javacsv.sourceforge.net).

### 2.  Master-Detail Items
Master-detail items are described by the two interfaces `Item` and `Items`.  They work in conjunction with the [Android Library](https://github.com/PhenoLibs/AndroidLibraryBuilder).

<img src="mstrdtl.png" alt="Master-Detail Interfaces" />

### 3.  `Dir`
The Java Library User app tests the Java Library utility class `Dir`.  It does so by creating three instances and calling `list()` on each one.  Why three instances and not one?  Because each instance receives a different `path` parameter in its constructor.  The `path` parameters differ from each other in that they each represent a distinct storage option.

`path`                                                |storage option
------------------------------------------------------|------------------------
`android.content.Context.getFiles()`                  |internal storage
`android.content.Context.getExternalFilesDir()`       |external private storage
`android.os.Environment.getExternalStorageDirectory()`|external public storage

In order for the third (external public storage) instance&rsquo;s `list()` to work the following element had to be added to the Java Library User app&rsquo;s `app/src/main/AndroidManifest.xml`:

```xml
<manifest . . .>
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    .
    .
    .
    <application . . .>
        <activity . . .>
            .
            .
            .
        </activity>
    </application>
</manifest>
```

If `compileSdkVersion` is 22 or lower adding the element to `AndroidManifest.xml` is sufficient for getting the third instance to work.  If `compileSdkVersion` is 23 or higher adding the element is necessary not but not sufficient: the app also must get permission from the user.  This is done in the [Android Library](https://github.com/PhenoLibs/AndroidLibraryBuilder) which subclasses `PermissionDir`.

### 4.  `get()`
In order for `Utils.get()` and `Utils.threadedGet()` to work the following element had to be added to the Java Library User app&rsquo;s `app/src/main/AndroidManifest.xml`:

```xml
<manifest . . .>
    <uses-permission android:name="android.permission.INTERNET" />
    .
    .
    .
    <application . . .>
        <activity . . .>
            .
            .
            .
        </activity>
    </application>
</manifest>
```
If you want to use one of these methods and your manifest lacks the permission then you should add it.

### 5.  BrAPI Client SDK
The BrAPI client SDK is three things.  First, it is the code a) generated by using the SwaggerHub website and b) written by Selby.  This code, a) and b), can be found in `io.swagger.client`.

Second, it is the code I (Pete Rosario) wrote to help me use the code in `io.swagger.client`.  (My code consists of, a lot of the time, subclasses of generated classes.)  My code can be found in `org.wheatgenetics.brapi1_3`.  

Third, the BrAPI client SDK is the JUnit tests I wrote.
