Before getting started with tests, let us understand Android directory structure briefly. This will help us know where we should place our tests and which directories we need to look at to see the Android code.

In Android Studio, in the left toolbar, click on Project. In the dropdown, select Android (if it is not already selected). Then you will see the directory structure as below.

The basic Android directory structure is as follows:
![Android basic dir structure](https://github.com/bitweft/book_information_espresso_demo/blob/master/wiki_assets/android_dir_structure/1-android_basic_dir_structure.png)

The details of important directories are mentioned below.

### app/manifests
This directory contains the [Manifest files](https://developer.android.com/guide/topics/manifest/manifest-intro) which describes essential information about our app to the Android build tools, the Android operating system, and Google Play. 

It contains details about what permissions the app needs, what activities are present in the app, etc.

### app/java/com.bookinformation
This is the directory that contains all the source code of the app.
It contains all the activities, models, helpers, etc.

### app/java/com.bookinformation (androidTest) 
This is the directory which contains all the component UI tests. This is the folder in which we will be writing Espresso tests.

### app/java/com.bookinformation (test)
This is the directory which contains all unit tests.

### app/res
This is the directory that contains all resources needed for the app. It contains all the layouts, drawables, string values, etc.
