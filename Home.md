### DEPLOY any branch to INTEGRATION
![](videos/jenkins.gif)

*** Need to Update Steps DO NOT FOLLOW THIS UNTIL UPDATED***

# Pre-Release steps
Before dark-prod release :
1. QA Sign off
    * Branch : Develop
    * Environment: https://atom.qa.ktp.io/testui
    * Nightly full regression results
2. What type of release is this?
    Check with team if its major/minor/patch release and decide a version. For example, `v0.1.0`

## atom-web steps
Create tag based on sign off

1. Checkout latest develop
   * `git checkout develop`
   * `git pull`

2. Update version
   * `npm version major| minor| patch` => Based on release type choose 1 option
   * `npm version patch`

3. Create release branch
   * `git checkout -b release/vX.X.X`
   * `git push --set-upstream origin release/vX.X.X`
   * `git push --tags`

4. Open a pull request to develop to be merged after release


## atom.api.pipeline steps
We use Atom.Api.Pipeline stack to create docker images + containers for testui
https://github.com/KaplanTestPrep/atom.api.pipeline

* `git checkout master`
* `git pull`
* `git checkout -b release/testui-vX.X.X`
* Update both yaml files for dark-prod and prod `prod/stacks/atom.web.testui/dark-prod/testui.yaml` `prod/stacks/atom.web.testui/prod/testui.yaml`
* Will need to update the tags in multiple lines to v'X.X.X' (2 for dark-prod, 3 for prod) - need to update all containers
https://github.com/KaplanTestPrep/Atom.Api.Pipeline/blob/master/prod/stacks/atom.web.testui/dark-prod/testui.yaml#L20
https://github.com/KaplanTestPrep/Atom.Api.Pipeline/blob/master/prod/stacks/atom.web.testui/dark-prod/testui.yaml#L38
https://github.com/KaplanTestPrep/Atom.Api.Pipeline/blob/master/prod/stacks/atom.web.testui/prod/testui.yaml#L20
https://github.com/KaplanTestPrep/Atom.Api.Pipeline/blob/master/prod/stacks/atom.web.testui/prod/testui.yaml#L38
https://github.com/KaplanTestPrep/Atom.Api.Pipeline/blob/master/prod/stacks/atom.web.testui/prod/testui.yaml#L56
* `git add .`
* `git commit -m 'bump testui to vX.X.X'`
* `git push --set-upstream origin release/testui-vX.X.X`
* Open Pull Request for merge to master **wait until after the release is finished to approve and merge**

# Push Image to Repository
https://jenkins.ktp.io/view/Atom/job/Atom/job/atom-web-testui/job/atom-web-testui/job/release%252Fv0.12.0/ (sample link, branch will eventually be deleted)
1. Go to the atom-web-testui folder in Jenkins until you see all branches.
2. Wait until the release branch appears (time interval for the multibranch pipeline to scan) 
3. After the release branch of atom-web-testui appears in Jenkins, click into it and use the "Build with Parameters" option on the left
4. Enter 'vX.X.X' in the gittag field. (push image should be false by default)
5. Click Build button to start the job to create the image which will be tagged as 'vX.X.X'.
6. When build is complete, go into the job, and click Console Output
7. Look for the line indicating the tagged version was pushed to the depository:
sample https://screencast.com/t/Ww6aVJchsf

# Dark-Prod Release
https://jenkins.ktp.io/view/Atom/job/Atom/job/atom-web-testui/job/Deploy%20-%20dark-prod/
1. Go to the dark prod build job (link above)
2. Select the Build with Parameters option on the left
3. Select the release branch of Atom.Api.Pipeline where the tags were incremented in the list (should be the format 'origin/release/vX.X.X')
4. Click the Build button to begin the job
5. When job completes, check git SHA and branch name by checking:
https://dark-testui-atom.ktp.io/cfg
6. Login through backdoor using this url `https://dark-atom.kaptest.com/login/atom` with a product code and an external user id. 
7. Quickly smoke test that `https://dark-atom.kaptest.com/testui` works

## Testing on Dark-Prod
1. Run regression suite on Dark-Prod
2. QA Sign off

# Prod Release
https://jenkins.ktp.io/view/Atom/job/Atom/job/atom-web-testui/job/Deploy%20-%20Prod/
1. Go to the prod build job (link above)
2. Select the Build with Parameters option on the left
3. Select the release branch of Atom.Api.Pipeline where the tags were incremented in the list (should be the format 'origin/release/vX.X.X')
4. Click the Build button to begin the job
5. When job completes check git SHA and branch name. Ensure you're logged in to backdoor and check:
https://testui-atom.ktp.io/cfg or https://prod-testui-atom.ktp.io/cfg
6. Login & verify can route to `https://atom.kaptest.com/testui`

# Post Release
1) Rebase release branch if needed
2) Merge release branch to develop
3) Delete the release branch on atom.web.testui
4) Reset master with release tag `git reset --hard vX.X.X` then `git push --force`
5) Merge atom.api.pipeline release branch (with yaml config changes) to atom.api.pipeline master

# Rollback
1. To rollback to previous version, need to change the version numbers back in the yaml files, and run the deploy step again.