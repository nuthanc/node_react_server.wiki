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

### Models
* 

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