**If your work is strictly UI related, and does not involve server-side application and/or Datastore changes, skip through to steps 4-5, 9-12, & 14-17.**  

1. Download & install the [Google Cloud SDK](https://cloud.google.com/sdk/docs/)   
2. Execute the `gcloud auth login` command in Terminal to complete the Google Cloud Platform web-based authorization with your own Google account  
3. To access the Cloud Datastore API, obtain your own project ID on the Google Cloud Platform by completing the brief [Using Cloud Datastore with Node.js](https://cloud.google.com/nodejs/getting-started/using-cloud-datastore) tutorial on how to configure, install, run, and deploy a Datastore-integrated application (see [wiki](https://github.com/systemaccounting/mxfactorial/wiki) for more documentation on Datastore)  
4. [Fork](https://help.github.com/articles/fork-a-repo/) the mxfactorial project on GitHub  
5. `npm install`  
6. Edit the `GCLOUD_PROJECT` variable in the project's [/config.js](https://github.com/systemaccounting/mxfactorial/blob/master/config.js) with your new Google Cloud Platform project ID to integrate your fork with the Cloud Datastore API  
7. `npm run local-ds` to start a local [Datastore Emulator](https://cloud.google.com/datastore/docs/tools/datastore-emulator) per the [gcloud Development Workflow](https://cloud.google.com/datastore/docs/tools/)  
    * **TROUBLESHOOTING TIP 1:** IF the `You need the [gcd-emulator] component to use the Google Cloud 
Datastore emulator.` error message is received, [identify](https://cloud.google.com/sdk/docs/managing-components#listing_components) and [install](https://cloud.google.com/sdk/docs/managing-components#installing_components) the missing components  
    * **TROUBLESHOOTING TIP 2:** IF the `ERROR: (gcloud.beta.emulators.datastore.env-init) The component manager is disabled for this installation` message is received, i) [install the Google Cloud SDK independently](http://stackoverflow.com/questions/28130637/gcloud-component-update-fails) of the operating system's package manager as advised by [Issue 336](https://code.google.com/p/google-cloud-sdk/issues/detail?id=336), ii) `sudo apt-get remove gcloud` to uninstall & avoid conflict with a competing gcloud installation, then iii) `gcloud components install cloud-datastore-emulator` along with [any other](https://cloud.google.com/sdk/docs/managing-components#installing_components) necessary components  
8. `npm run set-local-ds-env` to redirect the application's CRUD operations to the local Datastore Emulator  
    * **TROUBLESHOOTING TIP:** IF the Datastore Emulator's `env-init` is executed before it's started, the following error will be encountered per [Issue 212](https://code.google.com/p/google-cloud-sdk/issues/detail?id=212): `ERROR: (gcloud.beta.emulators.datastore.env-init) Unable to find env.yaml in the data_dir [/home/ubuntu/.config/gcloud/emulators/datastore]. Please ensure you have started the appropriate emulator.`  
9. Per the relevant npm script in the project's package.json, launch a development web server to auto-refresh the browser after saving changes:  
    * IF using **local** IDE: `npm run dev`  
    * ELSE using **cloud** IDE: `npm run webdev`  
      * webpack-dev-server requires a [manual fix on cloud9](https://community.c9.io/t/mixed-content-with-webpack-dev-server/3053/4)  
      * define ports according to [list of available ports](https://docs.c9.io/docs/run-an-application)  
10. Add code changes, tests included  
    * **REMINDER:** When webpack-dev-server's [Automatic Refresh](https://webpack.github.io/docs/webpack-dev-server.html#automatic-refresh) is NOT used during development, `npm run build` to produce a new build/bundle.js via webpack before running the application and testing changes      
11. Post any questions or comments in <https://gitter.im/systemaccounting/mxfactorial>  
12. Test final changes with a node web server:  
    * `npm run build`, then  
    * `npm run local-ds` (SKIP IF CHANGES ARE UI ONLY), then  
    * `npm run set-local-ds-env` (SKIP IF CHANGES ARE UI ONLY), then  
    * `npm start`  
13. After changes are complete, restore `mxfactorial` as the value for the `GCLOUD_PROJECT` variable in the project's /config.js  
14. [Create pull request](https://help.github.com/articles/using-pull-requests/) on GitHub  
15. Code changes are recognized as 'delivered' upon fulfillment of the following criteria: 
    * the new feature functions as expected,  
    * zero other features were broken by changes, and  
    * the build does not fail on Travis — **NOTE**: Travis does not build pull requests from forked repositories as a [security measure](https://docs.travis-ci.com/user/pull-requests#Security-Restrictions-when-testing-Pull-Requests). Therefore, test changes locally and/or use your own continuous integration solution, then await confirmation your code has passed testing on https://travis-ci.org/systemaccounting/mxfactorial  
16. [Follow](https://github.com/systemaccounting/mxfactorial/subscription) the project  
17. Now, continue to [sync your fork](https://help.github.com/articles/syncing-a-fork/) to stay current with the project  

***

The mxfactorial application is primarily a set of public endpoints with separate web servers for the web client & API. The web client's purpose is to offer an initial gateway for users while serving as an example for how developers may use the endpoints. Eventually, the web client will be separated into its own project as mxfactorial is not concerned with which third-party client is adopted by users (GUI is a separate concern).  

**Production URLs**  
All services will have `systemaccounting` at the project's base to match a `[BASE_URL]/systemaccounting/[RESOURCE]` URI pattern.  
Since ***[Mx!](http://www.systemaccounting.org/math_identity)*** identifies the application of a 'system-clock' as a data science solution for physics, `mxfactorial.org` will eventually be extended to service other variables.

**Current web client & API**: https://mxfactorial.appspot.com/

**Future Base URL**: http://mxfactorial.org *(currently redirects to web client URL; SSL yet to be added)*  

**Future Web client (NOT YET ACTIVE)**: http://mxfactorial.org/systemaccounting  
https://mxfactorial.appspot.com/systemaccounting *(ssl)*  

**Future API (NOT YET ACTIVE)**: http://api.mxfactorial.org/systemaccounting  
https://api.mxfactorial.appspot.com/systemaccounting *(ssl; [yet to be added](https://cloud.google.com/appengine/docs/flexible/nodejs/how-requests-are-routed))*  