The backend of the feed is organized into 3 specific systems, services, modules and the core (app.js). Services are a singleton which handle communication with a specific API or external application. For example, the Drupal service handles on Drupal requests. Modules take care of the applications functionality by using various services, calculating information and returning the data to the client. App.js ties everything together and takes care of loading global npm modules (eg: Express), initializing services & modules. 

# Defining routes 
If your service or module requires an HTTP route, please follow the current convention:

1. Create a router with express.Router() and name it router_service_or_module_name. For example, 

`var router_static = express.Router();`

2. Define the actual route with `app.use('path/to/', router_name);` If you're making a route for a module, use '/module/module_name', if it's for a service use '/service/service_name'. 
The final code should look like this,

`var router_static = express.Router();`
`app.use('/module/static', router_static);`

# Adding a service
1. Create the new file in /services, should be <service_name>.js
2. Add it to app.js with the following format (group it with the other services),

`this.service_stathat = require(__dirname + '/services/stathat');`

You can also supply parameters by using,

`....+ '/services/stathat')(somevariable);`

and then making your service file start with this, 

`module.exports = function(somevariable) {`

3. Add functions to your service file, use `this.somefunction = function` if it should be accessible from modules or use `function someFunction` if it should only be accessible within the service. 

# Adding a module 
1. Create a new JS file in /modules
2. Add it to app.js with the following format (assumes you've made a router for it, if not refer to the section at the top on doing so):

`this.module_campaigns = require(__dirname + '/modules/campaigns')(this, router_campaigns);`

3. Create your module exports, should look like this for all modules 

`module.exports = function(app, router){`

4. Define your routes using the router passed, treat it as a normal express route. 

`router.get('/staff-pick', function(req, res) {`

5. Use app to access any services you need `app.service_drupal.get('...`

