## Requirements

* The homepage should be landing page with information about Thunder, and the option to sign in to the portal in the top right. I envision it looking something like [this](https://dependabot.com/).
* On clicking `Sign In`, the user can sign in with email address or Github.
* The user can sign up using email address or Github if they don't have an account.
* The portal home screen must show all current Thunder deployments.
* Option to create a new deployment.
* When creating a new deployment, all configuration options are supplied in the form.
* Also support uploading a YAML file instead of going through the UI.
* Upon reviewing and clicking create, the portal must issue a command to the Management API to create the deployment.
* Clicking on a deployment will give more details about the deployment configuration.
* Allow editing of configuration.
* When done editing, the portal must issue a command to the Management API to update the deployment.
* Billing page must show current cost, previous bills, next bill date. Also show current payment information. Allow for auto-pay.