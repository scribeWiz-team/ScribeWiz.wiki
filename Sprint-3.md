# Summary for sprint 3

## Baptiste: 

## Stefan (Scrum Master): 
I managed to implement all my tasks this week, including some clean-up work after the big merge at the start of the sprint. I struggled with unifying Jetpack Compose with Fragments, but with much research I put together a solution that seems to work.
However, I also needed to finish my task from last sprint, which took up more time than expected, and made planning my work ahead a little more difficult. 

## Christopher:
During the last sprint, I refactored, fixed, and merged the recording fragment. Afterwards, I tackled some smaller tasks such as creating an app adaptive icon, improving the readme, and adding flow to the app's navigation drawer by connecting login with the menu. This week, I focused on adding functionality to the sharing fragment and writing corresponding tests.
One of the biggest challenges I encountered this week was with merging changes. I had difficulty accepting both changes to resolve conflicts in Android Studio, even when there wasn't a real conflict. To resolve this, I plan on exploring third-party tools to streamline the process and save time in the future. Additionally, I struggled with permissions for URIs and FileProviders, but managed to get file sharing working on Cirrus CI after making some compromises in the implementation.
I underestimated the time it would take to complete non-programming tasks, such as learning about app icons, merging and resolving conflicts, and testing frameworks for URIs and FileProviders. As a result, I spent several extra hours on these tasks. Although my time estimates for coding, testing, and debugging were accurate, I need to account for contingencies in the future to avoid overspending time on unexpected challenges.
Overall, I'm looking forward to finding more efficient methods for merging and resolving conflicts, and continuing to learn and grow as a developer. 

## Louis:
I implemented the displaying activity. I wasn't too aware of how JetpackCompose worked at first so I didn't understand directly that it was not really compatible with the side-effects the library relies on.
Other than that, I took some time finding how to use a local file (present on my PC directly) for tests, having to pass by the assets file and using the asset manager, but it is done now.
## Noé:
I implemented an interface between the storage on the phone and the application. For now, the files are stored in the external memory. I also created a fragment to display the stored files, and give the user the possibility to delete them. The difficulty now is to find a way to correctly deal with the permission requests, which could be a task for the next sprint.

## Overall team
As a team, there were significant improvements all around the board when comparing to the previous sprint. We had both of our stand-up meetings which, thanks to everyone being on top of their tasks, we could keep short and efficient. We managed to implement almost all of our tasks, and some in part. Our better understanding of libraries and hands-on android development also allowed us to help each other when problems arose, having much better communication among ourselves.