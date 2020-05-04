Welcome to the node_react_server wiki!

# React with Node

### App Overview
* Course Resources: https://docs.google.com/document/d/1ZVLphlOH0PEOUCd5v2UJVHiRSKuYjJI-AS4xQWYXmq8/edit
* Diagram Link: https://www.draw.io/?mode=github#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2FFullstackReactCode%2Fmaster%2Fdiagrams%2F01%2Fdiagrams.xml
* D 1-process:

### App User Flow Walkthrough
* D 2:

### Tech Stack
* D 3:

### App Mockups
* D 9:
* D 10:
* D 12:
* D 11:

### Application Architecture
* D 4:

### Relationship between Node and Express
* mkdir server and cd into it
* npm init
* Diagram Link: https://www.draw.io/?mode=github#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2FFullstackReactCode%2Fmaster%2Fdiagrams%2F02%2Fdiagrams.xml
* D 0-Node-vs-Express:
* D 0-ex: **Flow of Node and Express**

### Generating Express Apps
* Create index.js inside server dir
* Using commonjs module system as it's not available in node 
* If you want to use new features, follow this link
* https://www.codementor.io/@iykyvic/writing-your-nodejs-apps-using-es6-6dh0edw2o
* Calling express as a function generates a New application that represents a running Express App
* get and listen methods in index.js
* node index.js
* It appears as hanging
* Navigate to localhost:5000

### Express Route Handlers
* Diagram 1-r: *Router Handler*

### Heroku Deployment Checklist
* D 17-h: **Deployment Checklist**
* Diagram 16-d: First Time and Subsequent deployments
* process.env: Environmental variable
* Add node version in package.json between main and scripts
* Add start script

### Installing the Heroku CLI
* Diagram 16-d: First Time and Subsequent deployments
* New account in heroku.com
* Heroku cli via brew tap heroku/brew && brew install heroku
* heroku -v

### Verifying Heroku Deployment
* Having trouble login: https://stackoverflow.com/questions/49547326/self-signed-cert-in-chain-error-while-using-heroku-cli
* This did the trick:
```sh
sudo launchctl unload /Library/LaunchDaemons/com.netskope.stagentsvc.plist
```
```sh
heroku login
heroku create
# https://shrouded-garden-46362.herokuapp.com/ | https://git.heroku.com/shrouded-garden-46362.git
git remote add heroku https://git.heroku.com/shrouded-garden-46362.git
git push heroku master
# Use heroku buildpacks:set heroku/nodejs if the above fails
```
* Heroku push error: https://stackoverflow.com/questions/43362014/heroku-no-default-language-could-be-detected-for-this-app-error-thrown-for-no

