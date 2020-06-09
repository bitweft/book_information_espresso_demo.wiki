Now that we understand Activity and Layout, let us take a brief look at the activity and layout that are used for the Home Page of our Book Information Demo App. This will help us write our tests better.

### Home Activity
* You will find the HomeActivity in this location: `app/src/main/java/com/bookinformation/activities/HomeActivity.kt`
* This is a Kotlin Class which extends AppCompactActivity (which is a type of Activity)
* This Home Activity has details about which layout to display
* It also has details about what action should be performed when the button is clicked, etc.
![](https://github.com/bitweft/book_information_espresso_demo/blob/master/wiki_assets/home_page_activity_and_layout/1-home_page_activity.png)

### Home Layout
* Home Layout is found in this location: `/app/src/main/res/layout/activity_home.xml`
* It has details of what elements should be displayed
* The Home Layout has an EditText and a Button as shown below
* These elements also have an id attribute mentioned in `android:id`
* We will make use of these ids in our Espresso Tests
![](https://github.com/bitweft/book_information_espresso_demo/blob/master/wiki_assets/home_page_activity_and_layout/2-home_page_layout.png)