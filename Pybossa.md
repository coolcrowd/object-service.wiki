## Pybossa Platform

You can install your own platform instance or use instances like [crowdcrafting.org](http://crowdcrafting.org)

## Configure Pybossa to use it with CrowdControl
 
### Create a project

You need to set up one project per Pybossa instance. 
All your experiments for this platform will be published in the project.

1. Create a new project by clicking on `Create` in the menu bar.
2. Enter a name, short name and description for the project.
3. Go on by clicking on `Create`.
4. In the new view, uncheck `Allow Anonymous Contributors`.
5. Click `Save the changes`, to save the project. 

### Configure Platform

1. Open the user menu in the top right of the Pybossa platform site and click on `My Profile`.
2. Search for the API key and copy it to clipboard.
3. Paste it in the config file. You can find an example in the config.yml.sample file located in src/resource.
4. The url is the root address of the platform e.g. `pybossa.com` without a trailing slash.
5. The project id can be found in the `Settings` section, after selecting the project. 

### Start the Object-Service

Now you can start/restart the object-service, which will initialize the project for the given platform.
The project will contain three dummy tasks afterwards.
Those are used to authenticate users in the object-service and will display available experiments for the workers.

### Make the project public
Now that the project is not empty anymore we can publish it.

1. In the project menu select the `Info` tab.
2. Click `You can now publish it!` then click `Yes, publish it`.

From now on you can publish experiments in the Control-UI that signed in Pybossa users are able to participate in.