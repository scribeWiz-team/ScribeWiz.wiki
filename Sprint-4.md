# Summary for sprint 4

## Baptiste:
I made good progress on my tasks, I had to read some documentation about the musicxml file format and music theory. These steps took additional time, which I had not taken into account in my time estimate. I had no major blockers this print, but my task was longer than I expected (additional time to read documentation and unexpected features araising from my understanding of the documentation).

## Stefan: 
I faced serious problems during this sprint, having assigned myself a task that I could not find an appropriate solution to despite hours of research, and starting another only to reach the same fate. Finally, I managed to implement some of the core functionality of our app in the form of the Firestore database and its interaction with user profiles and the friends list.
I lost many hours this sprint trying to find solutions to tasks that would be much more difficult to implement than expected, and thus had to work until the very last minute. 

## Christopher:
In this week's scrum sprint, I focused on enhancing the audio recording capabilities by converting the Media Recorder to an Audio Recorder, streamlining signal processing in the process. Additionally, I developed and tested a new helper function to enable precise editing of single notes within musicxml files. Due to unforeseen challenges with the original task, I decided to address the editing issues that Stefan had faced. By starting with a generic, yet effective function for simple editing, I laid the groundwork for a more comprehensive editor, which will be implemented in the upcoming sprint.

## Louis:
I linked the library to the notes displayer, so now saved music file can be displayed. Not too much problems on my part during this sprint since I only had to link what I already had implemented, so I already understood the interface of the music displayer.
I had to do some research for adding some tests to the commit I made last week.

## Noé (Scrum Master):
I created a class in order to manage permissions request more easily and clean a bit the project (moving files into the good directories, fix some tests, update dependencies...).
As the permission testing seems to be not fully coverable, we decided to merge it anyway and improve coverage of the others part of the project.

## Overall team
We had a lot of problems when trying to find ways to implement the features we want. There seem to not be enough libraries to manipulate our format of music files. The pipeline of registering sounds, creating notes from that, and displaying the score is almost here and we are confident in the fact that things will connect well. However, editing music directly from the music score seems impossible, so we are trying to find other ways to let the user modify their compositions.
It is to note that (expectedly) the midterm period slowed down a bit the productivity of the team.