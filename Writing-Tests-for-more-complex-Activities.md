Now, let us look at writing tests for the BookDetailActivity.

Book Detail Activity is responsible for getting the information about a selected book and displaying it’s details like author name, publish date, etc.

This activity makes an API call: `http://openlibrary.org/books/<bookId>.json` and displays the results. This API requires a bookId. 

How does BookActivity get this bookId? Let us look at some App code to understand this.

## A brief look at BookDetail Activity
* You will find BookDetailActivity in the activities folder
![](https://github.com/bitweft/book_information_espresso_demo/blob/master/wiki_assets/tests_for_complex_activities/book_detail.png)
* In this activity, you will see that bookId is obtained by the following line:
```
bookId = intent?.extras?.getString("bookId").toString()
```
* This means that activity gets the bookId through Intent Extras

## What are Intents and Intent Extras in Android?
[An Intent](https://developer.android.com/reference/android/content/Intent) is an abstract description of an operation to be performed.

Intent Extra is a bundle of any additional information. This can be used to provide extended information to the component. This is one of the ways of sharing data between different activities.

The other ways of sharing information between activities in the app are Shared Prefs and SQL DB. If you’re interested, you can read about the pros and cons of each [here](https://stackoverflow.com/questions/6276358/pros-and-cons-of-sqlite-and-shared-preferences)

## How to write Espresso Tests for Activities that use Intent Extras?
Now we understand that BookDetailActivity class gets bookId from Intent Extras. And it uses this bookId to make an API call to get the book details.

So, when we write Espresso tests (which test the BookDetail Activity), we will have to ensure that bookId is passed in the IntentExtras.

Espresso allows us to do this with these 3 lines:
```
val intent = Intent()
intent.putExtra("bookId", "OL6800755M")
activityRule.launchActivity(intent)
```
The above 3 lines mean the following:
1. We create an object of Intent
2. We add an extra with key = bookId and value = OL6800755M
3. We now launch the Activity and pass intent as parameter while launching the activity

These 3 lines in our Espresso test ensures that the BookDetail activity gets bookId in IntentExtras.

Do note: For this kind of test where we need to pass an Intent to activity, we should ensure that activity is launched later. So, when we create an **ActivityTestRule, we have to mark launchActivity immediately as false.**

The test will look like this:
![](https://github.com/bitweft/book_information_espresso_demo/blob/master/wiki_assets/tests_for_complex_activities/test_with_intent_extras.png)

Points about the above test are:
1. Create an Activity Test Rule for BookDetailActivity
2. In the Activity Test Rule, mention that launchActivity immediately = false
3. Function that has @Before annotation will run before every Test in that class
4. Create an object of Intent
5. Add bookId in extras of the intent
6. Launch the activity with this Intent

Let’s say that out test asserts that the title is displayed:
```
    @Test
    fun checkBookTitleIsDisplayed() {
        onView(withId(R.id.title)).check(matches(isDisplayed()))
    }
```
As we are passing bookId in the Intent, when we run this test, we would expect it to pass.
**But it fails**.

Now, if we add a `Thread.sleep(50000)`, we will see that the test passes.
Why does this happen? 

To answer this, let us first understand UI thread and background thread in Android.

## UI Thread and Background Thread in Android
When an app is launched, the system creates a thread of execution for the application, called **"main"**. This thread is very important because it is in charge of dispatching events to the appropriate user interface widgets, including drawing events.
This is also called **UI thread**.

It is vital to the responsiveness of an application's UI that we do not block the UI thread.

So, when we have to perform operations that are not instantaneous (like API calls), we have to do them in separate threads called as **background threads**.
When the API response is received, we again use the UI thread to update the UI based on the response.

Espresso, does not know background thread operations are pending. Due to this, it tries to do the asserts immediately (even before the API response is received). And hence, the test fails.

We can `register IdlingResources` in order to fix this test reliably. Please do not use `Thread.sleep` in your test code for such cases.

## IdlingResources
[An Idling resource](https://developer.android.com/training/testing/espresso/idling-resource) represents an asynchronous operation whose results affect subsequent operations in a UI test. By registering idling resources with Espresso, you can validate these asynchronous operations more reliably when testing your app.

Developers will implement IdlingResources in the app codebase.
There are multiple ways they can implement it. One of the ways which is used in our Book Information Demo app is [SimpleIdlingResource](https://github.com/android/testing-samples/blob/master/ui/espresso/IdlingResourceSample/app/src/main/java/com/example/android/testing/espresso/IdlingResourceSample/IdlingResource/SimpleIdlingResource.java).

Let us look at the BookDetailActivity class again briefly to see how SimpleIdlingResource is used.
![](https://github.com/bitweft/book_information_espresso_demo/blob/master/wiki_assets/tests_for_complex_activities/idling_resources.png)
It is not very critical to understand in depth how IdlingResource has been implemented.
It is enough to understand that in this demo app, we have an IntentExtras called setIdlingresource.

## Registering IdlingResource in Test
We saw above that IdlingResource has been implemented in App code. But, for our Espresso test to pass, it has to know about this IdlingResource. So, we have to register it.

The way to do it is by adding these line in the `@Before` test block:
```
intent.putExtra("setIdlingResource", true)
IdlingRegistry.getInstance().register(activityRule.activity.idlingResource)
```
The details of the above lines:
1. We are adding an intentExtra called setIdlingResource = true (so that the app code creates an instance of SimpleIdlingResource() to track whether background tasks are running or not)
2. We register the IdlingResource so that Espresso waits for background tasks to be completed before executing the tests

## BookActivityDetail Test Code with Idling Resources and Intent Extras
```
@RunWith(AndroidJUnit4ClassRunner::class)
@LargeTest
class BookDetailActivityTest {
    @get:Rule
    val activityRule = ActivityTestRule(BookDetailActivity::class.java, true, false)

    @Before
    fun setup() {
        val intent = Intent()
        intent.putExtra("bookId", "OL6800755M")
        intent.putExtra("setIdlingResource", true)

        activityRule.launchActivity(intent)
        IdlingRegistry.getInstance().register(activityRule.activity.idlingResource)
    }

    @Test
    fun checkBookTitleIsDisplayed() {
        onView(withId(R.id.title)).check(matches(isDisplayed()))
    }

    @After
    fun tearDown() {
        IdlingRegistry.getInstance().unregister(activityRule.activity.idlingResource)
    }
}
```
Note: In the @After block (which runs after tests), it is important to unregister the Idling resource.  
Now, if we run this test, it will pass!