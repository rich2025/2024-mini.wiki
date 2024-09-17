Use HTTP Requests to interface with the REST API in order to retrieve and store user data.
##  Frontend
### Authentication with Firebase through Google
* Firebase Authentication is used to manage user sign-in and sign-out. Users can log in directly through a popup with their Google account. 
  Additionally, their user details are used to label response data sent to the Firebase Realtime Database.
* A REST API call is made using Axios to store user information. The POST request sends user data to a locally hosted Flask server in the backend.

##  Backend
### Handling API Requests
* A POST endpoint is used to retrieve user data from the request.
* A GET endpoint is used to request user data, and responds with the data in a JSON format.

## Raspberry Pi Pico Interface
### Data Collection
* Response time statistics are sent to a Realtime Database in Firebase using a PUT request. The data is formatted as JSON.
### User Identification
* To associate collected data with the corresponding user, a GET request retrieves the stored user ID.