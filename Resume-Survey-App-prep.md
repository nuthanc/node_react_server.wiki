### Survey App explanation
* Sendgrid is used to send mails
* Click on which link is recorded in SendGrid
* Tough part of recording responses from Surveyees

### What is Webhook
* Webhook is some external API that gives our App some sort of callback that an event just occurred
* In our case, Sendgrid sends notification to /api/surveys/webhooks about a User's click on a Choice etc
* Sendgrid's notification(i.e. response) consists of a List of objects
* Each object has email, URL, IP, event, timestamp etc
* We are interested in email and URL of click event in the above object
* The URL contains the surveyId and the choice

### Moongoose Model
* Model == Collection(table)
* Model Instance or Record == { id:1, name: "anna" }
* Diagram link: https://app.diagrams.net/?mode=github#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2FFullstackReactCode%2Fmaster%2Fdiagrams%2F02%2Fdiagrams.xml
* Users Collection can have different properties (D 6-2)
* But mongoose removes the above ability
* Schema will describe how the properties will look like
* mongoose model's 1st argument is the name of the collection and 2nd argument is schema
* mongoose.model creates a new Collection
* model does not override (Create once, use anywhere)
* Pull a schema out of mongoose using mongoose.model with only one argument
* new User creates a new instance of the User which represents a record
* Persisted using save method

### Models
* User model has **googleId(String) and credits(Number, default of 0)** as fields
* Survey model has **title(String), body(String), subject(String), recipients(RecepientSchema),yes(Number), no(Number), _user(Object, ref:User), dateSent(Date) and dateResponded(Date)**
* Recipient model has **email(String) and responded(Boolean, default 0f false)**

### App flow (Now check this flow in the code)
* Our User creates a survey with a simple yes/no question
* Express server creates an email template
* Uses Sendgrid to send email
* End-user clicks 'yes' or 'no' response
* Sendgrid notes response and sends it to our Express server
* Express Server records feedback in Mongo

### Purpose of LocalTunnel
* Sendgrid needs an IP(more specifically domain name) to send over to
* Local tunnel solves that issue for us(npm package name localtunnel)

### Passport
* Passport is an authentication middleware for Node that authenticates requests
* passport.initialize() initializes the authentication module
* passport.session() is another middleware that alters the request object and change the 'user' value that is currently the session id (from the client cookie) into the true deserialized user object
* To allow this to work correctly you must include serializeUser and deserializeUser functions in your custom code

### OAuth flow
* https://app.diagrams.net/?mode=github#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2FFullstackReactCode%2Fmaster%2Fdiagrams%2F02%2Fdiagrams.xml
* Diagram 3
* User clicks on Login
* This directs to localhost:5000/auth/google
* Express server forwards user's request to Google using Passport's authenticate with scope provided as profile and email
* Google asks User if they grant permission
* If the User grants permission, it directs to localhost:5000/auth/google/callback?code=456 (callbackURL provided in GoogleStrategy)
* Express server puts the User on hold and takes the **code** from the URL
* Then it sends a request to Google with code included
* Google sees the code in URL, replies with details about this User
* Express server gets User details and creates new record in database(User profile, accessToken etc is obtained in callback of GoogleStrategy)
* Set user ID in cookie for this user using Passport's serializeUser(user argument in this is provided from done function of GoogleStrategy) and kicks User back to localhost:3000
* When the User makes a follow-up request, the cookie gets automatically included with the request
* Then the Express server sees Cookie with user id(ex. 123) and authenticates it

### After OAuth flow
* Request sent to route handler
* Cookie-session extracts the data out of the cookie and assigns it to req.session
* Passport looks at req.session and pulls user-id out of req.session
* Id is sent to deserializeUser where user is obtained from user-id
* User model instance added to req.user

### Logging Out Users
* In authRoutes.js, /api/logout route handler
* req.logout is another function automatically attached by passport to req
* It takes the cookie and kills the id contained in the cookie

### Updating responded property using updateOne
* We are using updateOne instead of findOne
* We are doing this because we want to put the burden on Mongo and not on Express server, as there are too many recipients per Survey
* So we are using updateOne in which the entire update is taken care of in the Mongo world without pulling into Express
* updateOne's 1st argument is an object finding the match, 2nd argument is the object with the update