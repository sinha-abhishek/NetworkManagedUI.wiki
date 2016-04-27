Welcome to the NetworkManagedUI wiki!

# NetworkManagedUI
Android library which makes it easier to disable and enable UI elements whose action require presence of network connection

# Description
As the project gets bigger and needs to work offline/online I have felt need a way to segregrate and control some UI elements to be controlled centrally and can be easily disabled and enabled based on current connectivity state rather than doing network checks each time on handling click for these. So implemented a simple library, which makes it a little simpler to manage this without writing too much code or making each activity network aware. So, now this task requires a few simple steps

1. While making the xml layout, for all the views which require network the actionable add a android:tag with value 'networkdependednt'
2. Once your view is created call NetworkStatusReciever.RegisterParentView() with the parent view element and the context and that's all, your UI elements marked network dependent will be disabled in case network goes
3. In case if you need to apply grayscale to all disabled views you can pass a colorfilter to apply in case of disabling
4. You can also implement a callback to handle network callbacks in case you need specific items
    

#Example

This wiki shows an example on how to use this library. We will use a LoginActivity and let the Sign in button be enabled/disabled with network


* Step 0: Import the NetworkMannagedUI into Android studio and do a build. networkutil-release.aar will be created in the build folder
* Step 1: Create a new project NetworkManagerdUIExample with LoginActivity
* Step 2: Import the aar file into your workspace and add it as a dependency to your project
* Step 3: Open the activity_login.xml and make the following changes

 a) Add an id to root LinearLayout element so that we can access it from the code easily

        LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:tools="http://schemas.android.com/tools"
       android:layout_width="match_parent"
       android:layout_height="match_parent"
       android:gravity="center_horizontal"
       android:orientation="vertical"
       android:paddingBottom="@dimen/activity_vertical_margin"
       android:paddingLeft="@dimen/activity_horizontal_margin"
       android:paddingRight="@dimen/activity_horizontal_margin"
       android:paddingTop="@dimen/activity_vertical_margin"
       android:id="@+id/viewParent"
       tools:context="com.abhishek.networkexample.examplenetwork.LoginActivity">
 
 **b) Now to mark the Sign in button as network dependent add the tag 'networkdependent'

        <Button
                android:id="@+id/email_sign_in_button"
                style="?android:textAppearanceSmall"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_marginTop="16dp"
                android:text="@string/action_sign_in"
                android:tag="networkdependent"
                android:textStyle="bold" />

Step 4: Now in your activity you will need to register the parent view in onCreate to tell the lib that this activity may have some elements whose actions are dependent on network. Also we would pass a colorfilter to make the button appear a little different in case it is disabled. You can use a better color as one used here is just for reference. So just before onCreateView returns do following
    
    mProgressView = findViewById(R.id.login_progress);
    View parentView = findViewById(R.id.viewParent);
    ColorFilter disableColor = new LightingColorFilter(0xFFFFFFFF, 0xFFAA0000);
    NetworkStatusReceiver.RegisterParentView(parentView, getApplicationContext(), null, true, disableColor);
    

Step 5: That's it. Build and launch on your device. Click on sign in and you will see it will respond and give some error message. Now with app open move your phone to Airplane mode. You can see in 2-3 seconds Button color will change and you can see a message about network. Clicking on button will have no response now. If you come out of airplane mode now, you will see that color will change and button gets responsive again
    
