# API search frontend prototype

The search prototype queries the https://runsignup.com/rest/races endpoint provided by runsignup.com. The search criterion currently supported is searching by the race's name. A future version before final submission will be searching by state as that is useful for our user base. When that feature is implemented, it will be noted in this wiki page.

When a race is searched, rows will appear to the user and each row will show the respective race's name as well as link to the details page for that race. The race details page is currently under construction (aesthetically), but for now, the page shows the title, description, and date of the race event pulled from the https://runsignup.com/rest/race/:race_id endpoint. One of the challenges working with the API is that the response returns HTML for the description, making the rendering messy in the current prototype. However, for the purposing of the prototype, the data is returned successfully. More work will need to be done to handle the HTML and the overall styling of the details page.

One of the challenges faced when calling the https://runsignup.com/rest/ was CORS errors. To overcome this, middleware is being used as suggested by https://stackoverflow.com/questions/43262121/trying-to-use-fetch-and-pass-in-mode-no-cors. The middleware is hosted via the heroku app - https://hidden-mountain-72737.herokuapp.com/

This serves as a temporary fix as I am still learning the pros and cons of this fix, but there is not a lot of documentation with https://runsignup.com/rest on how to handle CORS errors when calling the resource. Since the middleware app needs to be started up, it might take a moment for the search to work as the middleware app is starting up when the API is called for the first time in a while.

Finally, the prototype can be accessed via https://my-marathon-journey.herokuapp.com/search