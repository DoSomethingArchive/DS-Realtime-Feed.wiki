Heroku is configured to automatically deploy the application every time the _master_ branch is updated. All development should be done in a feature branch and merged into dev. When it's time to deploy, dev is merged into master and the deploy auto triggers. 

For logs & restarting (assuming you have the Heroku Toolbelt & logged in with your DS account & have access), use the following:

`heroku logs|restart --app dsrealtimefeed`

You can also look at our StatHat which keeps a log of any events we should know about. Look for all of the stats under dsrealtime.

The dedicated channel for this application and the Member Counter is dsrealtime-apps 

Please ask Joe Kent (@deadlybutter) for the local env file required to run on local (temp solution). Also don't forget when you add variables in the env file to then add them in the Heroku environment.
