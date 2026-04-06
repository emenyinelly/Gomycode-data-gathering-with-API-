# Gomycode-data-gathering-with-API-
The objective  is to practice accessing and using NASA's public APIs to retrieve and manipulate space-related data, including obtaining an API key, making API requests, processing data into a pandas DataFrame, and exporting the results to a CSV file for sharing.

#Instructions
#In this checkpoint, we are going to practice consuming public APIs through the NASA public APIs portal.

#Portal description : The objective of this portal is to make NASA data, including imagery, eminently accessible to application developers and data professionals. Before starting to use its APIs endpoints, it's mandatory that you generate your API KEY and store it somewhere for later use. The API key acts as the user identifier when requesting the API. To get your KEY, fill in the provided form with your personal information, and then we shall receive an email containing your personal API KEY.

➡️ NASA API PORTAL

https://i.imgur.com/hisTmpk.png

 

Go to the NASA API portal and generate your API KEY
Import the requests package and store your API KEY in variable
Go back to portal website and click on 'browse APIs'
Click on the first dropdown menu, named 'APOD' and read its documentation
Follow the provided documentation to ask the API endpoint for the astronomy picture of the day. Get then display the image on your notebook.
Go through the list of the provided API endpoints once again and select 'Asteroids - NeoWs' option. Store the results in a pandas dataframe.
Do the necessary data pre-processing tasks on the previous result in order to get a clean dataframe with the following columns :
Asteroid ID
Asteroid name
The Minimal estimated diameter in Kilometre
Absolute_magnitude
Relative_velocity(km/s)
Try to export the new dataframe into a CSV file and share it with your colleagues
