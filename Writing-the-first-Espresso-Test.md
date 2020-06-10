Now, we are all set to write our first Espresso Test. We will write the first test for our Home Activity.

We will talk about the dependencies (libraries) for writing espresso tests later in the dependencies section. In the demo app, app dependencies for the tests are already present.

## Location of Test File
The location of Espresso tests will be: app/java/com.bookinformation (androidTest).  
![](https://github.com/bitweft/book_information_espresso_demo/blob/master/wiki_assets/writing_first_espresso_test/1-test_location.png)
 
For Home Activity related Espresso Tests, we will use (or create if not already present) a file called HomeActivityTest in the above folder. This is a Kotlin class file for our Home Activity tests.

## Breakdown of the contents of a typical Test file
A typical test file looks like this:  
![](https://github.com/bitweft/book_information_espresso_demo/blob/master/wiki_assets/writing_first_espresso_test/2-typical_test_structure.png) 

The important aspects are mentioned below:
### Runner
```
@RunWith(AndroidJUnit4ClassRunner::class)
```
* A runner is used for installing and interacting with the app
* We are using AndroidJUnit4ClassRunner in our tests

### Large Test Annotation
```
@LargeTest
```
* This is to classify the tests as large / medium / small
* This is optional

### Activity Rule
```
@get:Rule
    val activityRule = ActivityTestRule(HomeActivity::class.java, true, true)
```
* Activity Test Rule is for testing an Activity
* We specify the Activity that we want to test (in this case HomeActivity)
* We specify whether the Activity should be launched immediately
* We also specify whether the Activity should be placed into "touch mode" when started by specifying the initialTouchMode

### Test Method
```
@Test
fun checkSearchButtonIsDisabledWhenNoText() {...}
```

## Breakdown of a typical Espresso Test Method
A typical Espresso test looks like this:
```
onView(ViewMatcher)
    .perform(ViewAction)
    .check(ViewAssertion);
```

Let us understand this in greater detail.

### onView(ViewMatcher)
* onView is an Entry point to interactions with views
* ViewMatcher specifies which View the interactions should be performed on
* Example of how onView is written is: `onView(withId(R.id.search_books_button))`
* We can think of this as equivalent to `findElement(By.id(“search_books_button”))` that is typically used in Selenium / Appium tests

### perform(ViewAction)
* This is used to perform certain actions like “click” on the element selected earlier
* Example: `onView(withId(R.id.search_books_button)).perform(click())`

### check(ViewAssertion)
* This is to perform certain assertions on the selected element (view)
* Example to check if the search button is enabled: `onView(withId(R.id.search_books_button)).check(matches(isEnabled()))`

## Finding Locators
In order to get the ViewMatcher which is used to find the view element (onView()), we will need to understand how to get those locators.

* First option to get the locators is from the layout file. For example, we know that the Home Activity uses a layout called activity_home.xml. We can open this file and get the locator.
* Other option is to use Monitor or any other hierarchy capturing tool, to get the element locators from there.

## Our First Espresso Test
* Let us write a test to check that the search book button is not enabled when the app is launched.
* We will use `onView` to find the search_books_button
* We will use `check(matches(not(isEnabled())))` to assert that the button is not enabled
* The complete test class will look like this:
```
@RunWith(AndroidJUnit4ClassRunner::class)
@LargeTest
class HomeActivityTest {

    @get:Rule
    val activityRule = ActivityTestRule(HomeActivity::class.java, true, true)

    @Test
    fun checkSearchButtonIsDisabledOnLaunch() {
        onView(withId(R.id.search_books)).check(matches(not(isEnabled())))
    }

}
```

Great! We’ve written our first Espresso test.
Now, run the test and check if it passes.

You can check [this link](https://github.com/bitweft/book_information_espresso_demo/wiki/Running-Tests) to understand how to run the tests.