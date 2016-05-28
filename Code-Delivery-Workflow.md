1. [Fork](https://help.github.com/articles/fork-a-repo/) repo on GitHub  
2. `npm install`  
3. Per relevant npm script in project's package.json, launch development web server to auto-refresh browser after saving changes:  
    * IF using **local** IDE: `npm run dev`  
    * ELSE using **cloud** IDE: `npm run webdev`  
      (webpack-dev-server requires a [manual fix on cloud9](https://community.c9.io/t/mixed-content-with-webpack-dev-server/3053/4))  
4. Add code changes; tests included  
5. [Create pull request](https://help.github.com/articles/using-pull-requests/) on GitHub  
6. Code changes are recognized as 'delivered' upon fulfillment of the following criteria: 
    * the new feature functions as expected,  
    * zero other features were broken by changes, and  
    * the build does not fail on Travis  
7. Now, continue to [sync your fork](https://help.github.com/articles/syncing-a-fork/) to stay current with the project  