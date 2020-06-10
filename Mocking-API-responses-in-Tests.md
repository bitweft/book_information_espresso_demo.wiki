It is good that we got the BookDetailActivity related tests to pass. But, the test makes calls to the real API.
Sometimes due to a bad network, the API responses might take long and it will slow down our tests. Also, if the API has some issues, these component tests might start failing.

To avoid this, we can Mock the API response.

## MockWebServer for mocking response
We can mock our API responses by MockWebServer.
The code for doing so can be like this:
```
server = MockWebServer()
server.enqueue(MockResponse().setBody(MockResponses.successResponse))
server.start(InetAddress.getByName(OPEN_LIBRARY_HOST), OPEN_LIBRARY_PORT.toInt())
server.url("/books/OL6800755M.json")
```
Details about the lines in code:
1. Create an object of MockWebServer
2. Set a MockResponse in the queue of the MockWebServer
3. Start this MockWebServer in the given HOST and PORT
4. Mention which url path it should return this response for

Let us look at some of these aspects in more detail.

### MockResponse mentioned above (point 2) is just a dummy API response (Json as String)
```
object MockResponses {
    val successResponse = """
    {
        "title": "someTitle",
        "publish_date": "somePublishDate",
        "number_of_pages": 500,
        "by_statement": "someAuthor"
    }
""".trimIndent()
}
```
In Kotlin, ["object" keyword](https://kotlinlang.org/docs/tutorials/kotlin-for-py/objects-and-companion-objects.html) is to declare a Singleton class. It is used so that we can access the mock responses strings easily.

### Starting MockWebServer in particular Host and Port (point 3)
We would generally start the MockWebServer on “localhost”. When we do this, the Mock Web Server would be started on the device / emulator where we are running the test (and not your host computer).

Now, the production app should always call the real production APIs.
But the app that we use for Espresso testing should call a different endpoint (which is the end point of MockWebServer).
This can be achieved by having **different configs** for production app and test (qa) app.

Let us look at how to do this in Android code.

### Product Flavours and Configs
#### Product Flavours
In the build.gradle file (of app module), you will notice that there are 2 productFlavours:
1. qa (for testing)
2. prod (for production)
![](https://github.com/bitweft/book_information_espresso_demo/blob/master/wiki_assets/mocking_api_responses/product_flavour.png)
This is a way to define that we want to have two different types of builds - qa and prod builds.
The qa build name will end with “-test” as mentioned in versionNameSuffix.

#### Build Variants
When we define productFlavours, we should also be able to see those in build variants.
In the bottom left panel of Android Studio, you can see Build Variants:  
![](https://github.com/bitweft/book_information_espresso_demo/blob/master/wiki_assets/mocking_api_responses/build_variant.png)  
It contains both prod and qa flavour. It has a debug and release variant for each of those flavours.

#### Configs
It is possible to have separate configs for different product flavours.

In the project view, you can see that there is one Config for prod flavour and another one for qa flavour:  
![](https://github.com/bitweft/book_information_espresso_demo/blob/master/wiki_assets/mocking_api_responses/configs.png)  

If you open these config files (Kotlin files), you will see that production config has production API details:  
![](https://github.com/bitweft/book_information_espresso_demo/blob/master/wiki_assets/mocking_api_responses/prod_conf.png)  
But the test Config points to localhost and a port:  
![](https://github.com/bitweft/book_information_espresso_demo/blob/master/wiki_assets/mocking_api_responses/qa_conf.png)  

## Complete Espresso Test With Mock
Now that we have seen configs for QA build, seen how to mock responses and how to start the mock server, let us look at the complete test with mock.  
![](https://github.com/bitweft/book_information_espresso_demo/blob/master/wiki_assets/mocking_api_responses/complete_test.png)  
Congratulations! We have not used mock responses in our tests. This will make our test run faster.

Please check the next section to understand how to run tests when there are different product flavours and build variants.
