The majority of the documented code will exist in the files themselves, so the wiki will cover how the application works, with a emphasis on the front end, and back end of the program.

## How it works:

Myschedule works by using react, node.js and express, and MongoDB. When a user opens the app, react is used as the front end to display the app in their local browser on the local:host:3000, and sends a message to the backend to get the tasks that are located in the database. When the backend receives the request, it goes through the database (queries) to get the lists of tasks on the database and returns it as a json response since that is how MongoDB responses are coded. Then the frontend displays the json response in the user interface to display the tasks. Then the user can do whatever they want, based on the features we implemented they can add, delete or edit a task for example. Then whatever the user does on the front end, the backend processes the change in the front end and then updates the database to reflect the change. Once the back end completes the request, it sends it back to the frontend and the change appears as part of the user interface to reflect the action taken.

## Front end:

The front end is built use React which is a javascript library used for building user interfaces and in our application, is the front end of the application and how users interact with the code. It handles the user interactions and the user interfaces and the way it works it is takes user input and sends the input to the backed through API calls.

## Back end:

The back end is built with a combination of node.js and express. Node.js is a runtime environment used for express, and express is the back end of our web application, a framework, which handles HTTP requests and responses, manages data and handles the logic. As the middle layer, it handles the API request from the front end and processes the API request and then sends it to the database. 

## Database:

The database we choose is MongoDb because it was simple, clear, and more transparent to use compared to other databases. MongoDb is where all the information is stored from the users so if a user adds a task, it appears there, and the application works letting the backend access the database to read, update, delete, etc, the data it has on the application.

