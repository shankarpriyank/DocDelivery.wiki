# This page documents how **DocDelivery** was developed.
* The entire application is made using Kotlin, we have used [Jetpack Compose](https://developer.android.com/jetpack/compose?gclid=CjwKCAiAwomeBhBWEiwAM43YIBrIY1NRescNnRrwcywo4XuuFHyh01HWFyMYIav7RysGUbPPlcgjzxoClOIQAvD_BwE&gclsrc=aw.ds) to develop the UI and there are no layout XML files
* We have followed a mix of Clean Architecture and MVVM to develop the application. The whole codebase can be seen divided into features and each feature is then divided into data, domain and presentation
* The main focus of the application was to extract relevant information from the mails, hence we used [Gmail API](https://developers.google.com/gmail/api/guides), to fetch the emails of the user.
* We have used the [Navigation Component](https://developer.android.com/jetpack/compose/navigation), to navigate between different screen in the app, and also to implement the BottomNavigation Bar.
* We have used the [Accompanist](https://google.github.io/accompanist/insets/) library by Google to achieve the UI of the login screen.
* To preserve some useful information of the User, like name, email, profile photo URL, etc and to preserve the login state of the application, we have used [Shared Preferences](https://developer.android.com/training/data-storage/shared-preferences).
* We have also used [Lottie](https://lottiefiles.com/) to add animations in the application.
* To fetch the emails asynchronously, and to handle all the situations related to concurrency and parallelism in the app, we have used [Coroutines](https://developer.android.com/kotlin/coroutines?gclid=CjwKCAiAwomeBhBWEiwAM43YIBsVZArVVdgWVIhCfyVTwOftvyOtWDE7Tx3nyTsRrWfT4GSidL6TTxoCnysQAvD_BwE&gclsrc=aw.ds).
* The Dependency Injection framework which we have used is [Hilt](https://developer.android.com/training/dependency-injection/hilt-android)
* To cache the information that is shown to the user, we have leveraged [Room](https://developer.android.com/training/data-storage/room)
* We have also used [Flows](https://developer.android.com/kotlin/flow) a lot in our application.


***
# Utils
* We have used [Github Actions](https://github.com/features/actions), for CI, and to run some basics checks on every PR
* We have used [KtLint](https://github.com/pinterest/ktlint), for linting and formatting our code.
* We use a gitPreCommitHook, to run the basic linting checks to avoid mistakes as much as possible.