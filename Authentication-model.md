Authentication works in the app by using two main gems - Devise and Devise Token Auth. 

When a user goes to the frontend, the frontend app will check if a user object (with their access token) exists in the session. If not, it will redirect them to the login page. If they have not registered, they can select to go to the registration page. 

When the user enters their registration details and submits, the frontend app posts these to the Rails api. Devise Token Auth saves the new user in the database (using Active Record) and generates an access token. It returns the access token, the client ID, and the UID (the user's email, in this case). 

The frontend stores these details in the session and redirects them to the timeline page - logging them in. As the user details are now stored in the session, it will display that page and any other pages the user goes to. When the frontend calls the rails api to save a post or retrieve a list of posts, it MUST pass the access token, UID, and the client ID in the header. If so, the api recognises the user and allows them to complete the action. Additionally, there will be logic to check that, for example, a user is updating a post they created.

Here is a diagram of how the frontend is calling the api to login, register, and access other endpoints: https://photos.app.goo.gl/hWg6vSVuxju5qvw58