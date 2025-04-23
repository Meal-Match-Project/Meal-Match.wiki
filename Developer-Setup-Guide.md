To start:
* Download a fresh copy of the repository
* Open a terminal and navigate to the folder where the repository is stored. Once in this folder, navigate to the "meal-match" folder with the command "cd meal-match"
* Download the .ENV file and add it to the meal-match folder
* Start your database by using the steps listed below
* In a node terminal in the meal-match directory, type "npm i"
* Once all of the libraries have been installed, type "npm run dev"
* navigate to localhost:3000 in a browser window to load the site

To start a database in MongoDB:
* Log into your MongoDB account or create one
* In the "Projects" tab, click on "New Project"
* Enter the information desired for your new project
* This will give you a connection string for your new project. Copy this connection string to your .ENV file. It should be formatted "MONGODB_URI=mongodb+srv://(your server information and connection string)"
* To view your database interactively, use MongoDB compass