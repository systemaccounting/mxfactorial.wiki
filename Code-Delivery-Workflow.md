1. Download & install the [Google Cloud SDK](https://cloud.google.com/sdk/docs/)   
2. Obtain your own project ID on the Google Cloud Platform by completing the 'Creating an Authorized Service Object', 'Storing data', and 'Running a query' instructions on the [Getting started with Google Cloud Datastore API](https://cloud.google.com/datastore/docs/datastore-api-tutorial) page (see [wiki](https://github.com/systemaccounting/mxfactorial/wiki) for more on Datastore)  
3. [Fork](https://help.github.com/articles/fork-a-repo/) the repo on GitHub  
4. `npm install`  
5. Edit the GCLOUD_PROJECT variable in the project's [/config.js](https://github.com/systemaccounting/mxfactorial/blob/master/config.js) with your own Google Cloud Platform project ID to integrate with the Datastore  
6. Per the relevant npm script in the project's package.json, launch a development web server to auto-refresh the browser after saving changes:  
    * IF using **local** IDE: `npm run dev`  
    * ELSE using **cloud** IDE: `npm run webdev`  
      (webpack-dev-server requires a [manual fix on cloud9](https://community.c9.io/t/mixed-content-with-webpack-dev-server/3053/4))  
7. Add code changes, tests included  
8. Post any questions or comments in <https://gitter.im/systemaccounting/mxfactorial>  
9. [Create pull request](https://help.github.com/articles/using-pull-requests/) on GitHub  
10. Code changes are recognized as 'delivered' upon fulfillment of the following criteria: 
    * the new feature functions as expected,  
    * zero other features were broken by changes, and  
    * the build does not fail on Travis  
11. Now, continue to [sync your fork](https://help.github.com/articles/syncing-a-fork/) to stay current with the project  