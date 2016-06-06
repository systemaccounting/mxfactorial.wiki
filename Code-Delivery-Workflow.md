**If your work is strictly UI related, and does not involve server-side application and/or Datastore changes, skip steps 1, 2, 3, 6, 7, & the 'REMINDER' on 11.**  

1. Download & install the [Google Cloud SDK](https://cloud.google.com/sdk/docs/)   
2. Execute the `gcloud auth login` command in Terminal to complete the Google Cloud Platform web-based authorization  
3. Obtain your own project ID on the Google Cloud Platform by completing both the ***Before you begin*** checklist and the ***Download and run the app*** section of the [Using NoSQL with Node.js](https://cloud.google.com/nodejs/getting-started/using-cloud-datastore) page (see [wiki](https://github.com/systemaccounting/mxfactorial/wiki) for more documentation on Datastore)  
4. [Fork](https://help.github.com/articles/fork-a-repo/) the mxfactorial project on GitHub  
5. `npm install`  
6. Edit the GCLOUD_PROJECT variable in the project's [/config.js](https://github.com/systemaccounting/mxfactorial/blob/master/config.js) with your own Google Cloud Platform project ID to integrate with the Datastore  
7. Start a [Datastore Emulator](https://cloud.google.com/datastore/docs/tools/datastore-emulator) per the [gcloud Development Workflow](https://cloud.google.com/datastore/docs/tools/) document to test Datastore changes locally  
8. Per the relevant npm script in the project's package.json, launch a development web server to auto-refresh the browser after saving changes:  
    * IF using **local** IDE: `npm run dev`  
    * ELSE using **cloud** IDE: `npm run webdev`  
      * webpack-dev-server requires a [manual fix on cloud9](https://community.c9.io/t/mixed-content-with-webpack-dev-server/3053/4)  
      * define ports according to [list of available ports](https://docs.c9.io/docs/run-an-application)  
9. Add code changes, tests included — **NOTE**: When webpack-dev-server's [Automatic Refresh](https://webpack.github.io/docs/webpack-dev-server.html#automatic-refresh) is NOT used during development, execute the `webpack` command to produce a new build/bundle.js before testing changes      
10. Post any questions or comments in <https://gitter.im/systemaccounting/mxfactorial>  
11. [Create pull request](https://help.github.com/articles/using-pull-requests/) on GitHub  
    * **REMINDER**: Restore `mxfactorial` as the value for the `GCLOUD_PROJECT` variable in the project's /config.js before submitting your pull request  
12. Code changes are recognized as 'delivered' upon fulfillment of the following criteria: 
    * the new feature functions as expected,  
    * zero other features were broken by changes, and  
    * the build does not fail on Travis — **NOTE**: Travis does not build pull requests from forked repositories as a [security measure](https://docs.travis-ci.com/user/pull-requests#Security-Restrictions-when-testing-Pull-Requests). Therefore, test changes locally and/or use your own continuous integration solution, then await confirmation your code has passed testing on https://travis-ci.org/systemaccounting/mxfactorial  
13. Now, continue to [sync your fork](https://help.github.com/articles/syncing-a-fork/) to stay current with the project  

***

**Production URLs**  
All services have `systemaccounting` at the project's base to match a `[BASE_URL]/systemaccounting/[RESOURCE]` URI pattern.  
Since ***[Mx!](http://www.systemaccounting.org/math_identity)*** identifies the application of a 'system-clock' as a data science solution for physics, `mxfactorial.org` will eventually be extended to service other variables.

**Base**: http://mxfactorial.org *(currently redirects to web client URL; SSL yet to be added)*  

**Web client**: http://mxfactorial.org/systemaccounting  
https://mxfactorial.appspot.com/systemaccounting *(ssl)*  

**API**: http://api.mxfactorial.org/systemaccounting  
https://api.mxfactorial.appspot.com/systemaccounting *(ssl; [yet to be added](https://cloud.google.com/appengine/docs/flexible/nodejs/how-requests-are-routed))*   