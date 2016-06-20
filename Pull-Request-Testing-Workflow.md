1. [Clone](https://help.github.com/articles/cloning-a-repository/) the mxfactorial project since pull requests reference this repository rather than forks  
2. Identify the intended [pull request](https://github.com/systemaccounting/mxfactorial/pulls) ID  
3. Execute the `git fetch origin pull/ID/head:BRANCH` in Terminal to create a branch locally from the pull request (replacing 'ID' with pull request ID, and 'BRANCH' with whatever name you wish to issue the local branch you're creating, e.g. `git fetch origin pull/22/head:homescreen-ui`)   
4. Switch to the new branch created with the `git checkout BRANCH` command, e.g. `git checkout homescreen-ui`  
5. `npm install` to install any new npm packages contained in the pull request  
6. `npm run build` to produce a new build/bundle.js with the new changes  
7. `npm start` to start a node server  
8. Test changes added in pull request  
9. Update pull request with test results in a comment  
 * If there are any results where observed ≠ expected, copy+paste+edit the Failure Report Template in the comment  
10. `git clean -df` to remove untracked files from git  
11. `git checkout -- .` to remove unstaged changes from git  
12. `git checkout master` to switch back to master branch  
13. `git branch -D BRANCH` to delete testing branch (e.g. `git branch -D homescreen-ui`)  