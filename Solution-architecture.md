Initially our app consisted of a purely Ruby on Rails server, built in the MVC pattern. The server would provide a  set of endpoints to serve the web pages, and to receive requests to create, update, and delete data. 

These endpoints would route requests to the relevant controller (e.g. a request to create a post would go to the posts controller), which would in turn use the relevant model to CRUD the data (e.g. instructing the post model to create a post), before returning the right response to the client (e.g. after the post is created, redirecting to the posts page, which would then render the posts view to display all posts). 

We used Devise to handle all authentication. It provided an end-to-end solution for managing authentication, including registration, login, and authenticating requests to protected endpoints. 

When we switched to React, all the views were moved to a completely separate frontend app, and the backend was converted to a pure api with no ability to render views. In addition, we had to change how we authenticated. Previously Devise had handled this all for us, but in the updated solution we also used the 'Devise Token Auth' gem - see the Authentication wiki page for more info: https://github.com/acodeguy/acebook-rails-gang-of-four/wiki/Authentication-model.


