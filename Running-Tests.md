## Running Tests From Android Studio
We want to run the tests on QA product Flavour since this is the build that uses mock responses.

So, on Android studio, ensure that you select the qaDebug build variant first. After that, you can run the test by clicking on the play button.  
![](https://github.com/bitweft/book_information_espresso_demo/blob/master/wiki_assets/running_tests/running_tests.png) 

## Running Test From Command Line
To run the tests against the QA Debug variant alone, we can run this command from the project repository location:
```
./gradlew connectedQaDebugAndroidTest
```

If we did not have build variants or wanted to run the test against them all, we could use: `./gradlew connectedAndroidTest`

But in our case, since we want to run it against the QADebug build variant only, we should run it using the command: `./gradlew connectedQaDebugAndroidTest`

