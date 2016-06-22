**If your work is strictly UI related, and does not involve server-side application and/or Datastore changes, skip through to steps 4-6, 9-14, 17-20.**  

1. Download & install the [Google Cloud SDK](https://cloud.google.com/sdk/docs/)   
2. Execute the `gcloud auth login` command in Terminal to complete the Google Cloud Platform web-based authorization with your own Google account  
3. To access the Cloud Datastore API, obtain your own project ID on the Google Cloud Platform by completing the brief [Using Cloud Datastore with Node.js](https://cloud.google.com/nodejs/getting-started/using-cloud-datastore) tutorial on how to configure, install, run, and deploy a Datastore-integrated application (see [wiki](https://github.com/systemaccounting/mxfactorial/wiki) for more documentation on Datastore)  
4. [Fork](https://help.github.com/articles/fork-a-repo/) the mxfactorial project on Github  
5. [Create pull request](https://help.github.com/articles/using-pull-requests/)  
6. `npm install`  
7. Edit the `GCLOUD_PROJECT` variable in the project's [/config.js](https://github.com/systemaccounting/mxfactorial/blob/master/config.js) with your own Google Cloud Platform project ID to integrate your fork with the Cloud Datastore API  
8. Edit the `BASE_URL` constant in the project's [/app/constants/index.js](https://github.com/systemaccounting/mxfactorial/blob/master/app/constants/index.js) with your local/development web server's address & port to connect the web client to the Datastore  
9. Per the relevant npm script in the project's package.json, launch a development web server to auto-refresh the browser after saving changes:  
    * IF using **local** IDE: `npm run dev`  
    * ELSE using **cloud** IDE: `npm run webdev`  
      * webpack-dev-server requires a [manual fix on cloud9](https://community.c9.io/t/mixed-content-with-webpack-dev-server/3053/4)  
      * define ports according to [list of available ports](https://docs.c9.io/docs/run-an-application)  
10. Add code changes, tests included  
    * **REMINDER:** When webpack-dev-server's [Automatic Refresh](https://webpack.github.io/docs/webpack-dev-server.html#automatic-refresh) is NOT used during development, `npm run build` to produce a new build/bundle.js via webpack before running the application and testing changes      
11. Post any questions or comments in <https://gitter.im/systemaccounting/mxfactorial>  
    * **NOTE:** Gitter email notifications may be restricted to @mentions under *'Room settings'*  
12. Test final changes with a node web server:  
    * `npm run build`, then  
    * `npm start`  
13. Produce **zero failures** with `npm test`  
14. Produce **zero failures** with `npm run lint` (no message will print if linting detects zero failures)  
15. Confirm [entities](https://cloud.google.com/datastore/docs/concepts/overview#comparison_with_traditional_databases) persist as expected in your Google Cloud Platform [Datastore Console](https://console.cloud.google.com/datastore)  
16. After changes are complete, restore `mxfactorial` as the value for the `GCLOUD_PROJECT` variable in the project's /config.js and `https://mxfactorial.appspot.com/systemaccounting` as the value for the `BASE_URL` constant in /app/constants/index.js    
17. Add a "ready for testing" comment to your pull request  
18. Code changes are recognized as 'delivered' upon fulfillment of the following criteria: 
    * the new feature functions as expected,  
    * zero other features were broken by changes, and  
    * the build does not fail on Travis — **NOTE**: Travis does not build pull requests from forked repositories as a [security measure](https://docs.travis-ci.com/user/pull-requests#Security-Restrictions-when-testing-Pull-Requests). Therefore, test changes locally and/or use your own continuous integration solution, then await confirmation your code has passed testing on https://travis-ci.org/systemaccounting/mxfactorial  
19. [Follow](https://github.com/systemaccounting/mxfactorial/subscription) the project  
20. Now, continue to [sync your fork](https://help.github.com/articles/syncing-a-fork/) to stay current with the project  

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