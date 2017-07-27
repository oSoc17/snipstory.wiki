Homepage -> Story select -> Story -> Crafts -> Share -> Detail

Homepage is where the application starts, it gives some basic information and has the entry point to the core feature, the story.

Story select is where the user will be able to choose one of the given stories and experience it.
This uses a fetch that gets all the stories and then just randomizes 3 out of it.

The story itself is build modular using "modules" these are small types of blocks (QuizModule, ImageQuizModule, ...). These are all findable in components/modules.
It uses a firebase listener for room (database entry room) changes and reflects these when they occur. Everytime a module is answered this is updated to firebase.
This way users can work together and get visual feedback on who (from the users) answered the question.

Crafts is mainly a informative page, it just maps over craft suggestions and displays these in foldables.

Share is where the users can upload their own "snipper" (snipper = the term we use for a craft, upload, creation, ...).
It uses a UploadBox component where the upload is handled.
It has uploadFile and sendCreation, where the uploadFile uploads the given file and sendCreation adds the creation data to the database.
The upload happens seperatly to get a preview on the site of what the upload looks like.
This currently works for video and image. Uploading another filetype hasn't been tested yet.
After sending their creation they get a button to go to their detail page.

The detail page is where a snipper has its own place. It gives some information about the snipper and gives some share options.
These can also be shared using the link. The button on there is a call to action for people who like what they see and try it themselves. 