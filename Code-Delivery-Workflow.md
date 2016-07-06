1. [Fork](https://github.com/systemaccounting/mxfactorial#fork-destination-box) & [follow](https://github.com/systemaccounting/mxfactorial/subscription) the mxfactorial project on Github ([help](https://help.github.com/articles/fork-a-repo/))  
2. [Create a pull request](https://help.github.com/articles/using-pull-requests/) with an initial commit to publish your work in progress, thus enabling coordination with other developers  
3. `npm install`  
    * IF a `gyp ERR! build error` is received during the installation of the kerberos package, then:  
      * `sudo apt-get update`  
      * `sudo apt-get install -y libkrb5-dev`  
      * `npm install` again  
4. Edit the `BASE_URL` constant in the project's [/app/constants/index.js](https://github.com/systemaccounting/mxfactorial/blob/master/app/constants/index.js) with your local/development web server's address & port  
5. Per the relevant npm script in the project's package.json, launch a development web server to auto-refresh the browser after saving changes:  
    * IF using **local** IDE: `npm run dev`  
    * ELSE using **cloud** IDE: `npm run webdev`  
      * webpack-dev-server requires a [manual fix on cloud9](https://community.c9.io/t/mixed-content-with-webpack-dev-server/3053/4)  
      * define ports according to [list of available ports](https://docs.c9.io/docs/run-an-application)  
6. Add code changes, tests included  
    * **NOTE 1:** Database changes do not currently require additional permissions/access since the database is abiding by an unrestricted [security rule](https://firebase.google.com/docs/database/security/) throughout initial development; open to the public (see [wiki](https://github.com/systemaccounting/mxfactorial/wiki) for documentation related to database changes on Firebase)  
    * **NOTE 2:** When webpack-dev-server's [Automatic Refresh](https://webpack.github.io/docs/webpack-dev-server.html#automatic-refresh) is NOT used during development, `npm run build` to produce a new build/bundle.js via webpack before running the application and testing changes  
7. Post any questions or comments in <https://gitter.im/systemaccounting/mxfactorial>  
    * **NOTE:** Gitter email notifications may be restricted to @mentions under *'Room settings'*  
8. Test final changes with a node web server:  
    * `npm run build`, then  
    * `npm start`  
9. Produce **zero failures** with `npm test`  
10. Produce **zero failures** with `npm run lint` (no message will print if linting detects zero failures)  
11. Add a "ready for testing" comment to your pull request  
12. Code changes are recognized as 'delivered' upon fulfillment of the following criteria: 
    * the new feature functions as expected,  
    * zero other features were broken by changes, and  
    * the build does not fail on Travis — **NOTE**: Travis does not build pull requests from forked repositories as a [security measure](https://docs.travis-ci.com/user/pull-requests#Security-Restrictions-when-testing-Pull-Requests). Therefore, test changes locally and/or use your own continuous integration solution, then await confirmation your code has passed testing on https://travis-ci.org/systemaccounting/mxfactorial  
13. Now, continue to [sync your fork](https://help.github.com/articles/syncing-a-fork/) to stay current with the project  

***

The mxfactorial application is primarily a set of public endpoints with separate web servers for the web client & API. The web client's purpose is to offer an initial gateway for users while serving as an example for how developers may use the endpoints. Eventually, the web client will be separated into its own project as mxfactorial is not concerned with which web client users adopt (GUI is a separate concern).  

**Production URLs**  
All services have `systemaccounting` appended to the project's base to match a `[BASE_URL]/systemaccounting/[RESOURCE]` URI pattern.  
Since ***[Mx!](http://www.systemaccounting.org/math_identity)*** identifies the application of a 'system-clock' as a data science solution for physics, `mxfactorial.io` will eventually be extended to service other variables.

**Web client**: https://mxfactorial.io/

**API**: https://mxfactorial.io/systemaccounting

**Future API**: https://api.mxfactorial.io/systemaccounting