# Introduction

The branching strategy is based on a modified version of the Branch Per Feature branch workflow model (described in [this post by its originator, Adam Dymitruk).](http://dymitruk.com/blog/2012/02/05/branch-per-feature/)  Here are the elements of this strategy:

* All work is done in feature branches. Features should be as independent of other features as possible.
* All feature branches start from a common point (master) and merge in changes to master regularly to stay in sync and to resolve conflicts.
* Merge regularly into a throw-away integration branch for developers to test with other developing features. (e.g., dev-sprint-31)
* A release candidate branch is created off master and gets all completed features merged into it; it is recreated from master at the end of every sprint (e.g., rc-sprint-31, rc-sprint-32, etc). Manual/automatic testing is done on the RC branch.
* Once the RC branch is stable and deemed releasable, it is frozen to await any pending translations. This is typically the end of the sprint.
* * If we arrive near the end of the sprint and it is likely that we cannot stabilize the RC, a new RC branch is cut from master. This would have a name like rc-sprint-31-2. The team merges the stable feature branches into this new RC. The new RC is regressed for bugs and becomes our forward moving release branch. This process can be repeated until the team has a stable RC.
* * The numbering for the rc will start as rc-sprint-31, and any additional branches will add a -# as a suffix, start with rc-sprint-31-2 and increment by one, if necessary.  rc-sprint-31-3 would be next.
* RC is merged to master. This is not ideal, but since translations can take a week or more, and we need last sprints features to continue on with the current sprints work, we have made this compromise. Although translations are not yet ready, the features should be 100% stable.
* Once translations are in, they are integrated with master on their own branch. Once these are verified, they are merged to master.
* Master is tagged for release and released.
* New sprint branches are cut from master. Master can be merged down (or rebased) into an long-standing feature branch (an epic or a feature that is being carried across sprints).
* * The previous sprint branches can be deleted. Features that were merged to master (through the RC) can be deleted as well. Pro-tip: if we do this through the Github UI, the branches can be undeleted.

# Feature Workflow
## Start new feature

Our features are based on JIRA stories/bugs, and as such, we will name the branches accordingly. In the JIRA agile dashboard, move your assigned story from To Do to In Progress. Your branches are always based on master.  Features and branches are named LOP-<feature#> where <feature#> is a 3 or 4 digit number (e.g. LOP-332).

CHANGED FOR CODE

` $ git fetch
$ git checkout –b LOP-332 origin/master –-no-track`

` $ git fetch`
` $ git checkout –b LOP-332 origin/master –-no-track`

`$ git fetch`

` $ git checkout –b LOP-332 origin/master –-no-track`




This creates a local branch that does not track any remote branch.  The –-no-track option makes sure that the branch does not track master. If you want your local branch to track the corresponding remote branch,  do a push with a -u option (only need to use the -u once).

` $ git push –u origin LOP-332   # this is optional for setting up tracking with remote branch`

This can be done immediately after creating the branch or after doing work on the branch and committing.  
## Work on a feature

Checkout the feature branch if you are not currently on it.

` $ git checkout LOP-901`

Pull from the remote often if others are working on this feature to get their changes and avoid conflicts.

` $ git pull origin LOP-901`

Do work.  Make changes. Test locally.  Commit changes.  Push changes to the remote.

`$ git add <files to stage for commit>`
`$ git commit –m “my wonderful changes”`
`$ git push origin LOP-901`

## Test your feature on the dev integration stack

When you feel it is ready, and your tests pass, merge it into the sprints dev integration branch. You may run into conflicts.  If you do, resolve and push.  Pushing to the dev branch will cause CI to kick off a build and deploy on the dev stack.

`$ git checkout dev-sprint-<current sprint number>`
`$ git pull`
`$ git merge --no-ff origin/LOP-901`
`$ git push`

Test your changes on the dev stack. When you feel it is working with other changes on the dev stack, you are ready to open a pull request to the RC branch.
## Open a Pull Request

Once the feature is complete and ready to hand off to PV, in the JIRA agile dashboard, move your assigned story from In Progress to Completed. Now you need to generate a pull request on GitHub. From GitHub, find the repository you are working with, and click on the Compare & Review button. 

[Lopez > GIT Branching Workflow > pull-request-1.png]

This will take you to a screen where you tell GitHub what you basing your request on, and which branch you are requesting a review of. The base branch should be the current sprints RC branch, and the compare branch should be your branch. In the example below, the compare branch is LOP-396.

[Lopez > GIT Branching Workflow > pull-request-2.png]


When the pull request is created, assign it to another developer and an email will be generated to them requesting a review of your code. In addition, CI will kick off a test build of your feature without actually deploying the feature. The status of that build will appear in the status page for the pull request. In the JIRA agile dashboard, move your assigned story from In Progress to Completed and assign it to the developer who is reviewing the pull request.

When the pull request has been reviewed and approved, the feature branch can be merged using the Merge pull request button. There is a good article on GitHub help that describes the nitty gritty of [Using Pull Requests](https://help.github.com/articles/using-pull-requests). It is recommended that you review this article if you are unfamiliar with using pull requests on GitHub.  

In the JIRA agile dashboard, the developer merging the pull request assigns the story to the product owner.  Once the product owner reviews and approves it, the product owner moves it from Completed to PV Ready in the JIRA agile dashboard and assigns it to the PV individual who will be doing the testing.  This alerts PV that the feature is ready for testing.
## Feature tested by PV

Once the feature has been tested and approved on the test stack, PV will PV will move the story from PV Ready to Done in the JIRA agile dashboard.
## An unstable RC near sprint-end

From time to time, we may run into the situation where we have merged unstable code to our RC and are not able to stabilize it by sprint end. This is an event that must be recognized as early in the sprint as possible. We cannot wait until the last day of the sprint to declare an RC as too unstable. When this happens, we create a new RC for the sprint, and re-merge stable features to this RC. The new RC is fully regressed, and this is why we must detect the need for the new RC early in the sprint as possible.

`$ git checkout master`
`$ git pull`
`$ git checkout -b rc-sprint-<current sprint number>[-<rcversion>] --no-track`
`$ git push -u origin rc-sprint-<current sprint number>[-<rcversion>]`

`# Merge desired features to new RC branch`
`$ git merge origin/stable-feature1`
`$ git merge origin/stable-feature2`
`...`
`$ git push`

##Sprint End

Once the features in the RC are deemed stable, it is ready to be merged to master. Ideally we would wait to do this until after the translations are in, but since that can take a week or more, we have made this compromise. The RC should still be 100% feature stable.


` $ git checkout master`
` $ git pull`
` $ git merge origin/rc-sprint-<current sprint number>[-<rcversion>]`

# Release Workflow
## Generate Translations

Update translation files

If there is new text that needs to be translated for the release, the language yml files need to be sent to the translators.  Create a branch off of the RC for integrating new translated text.

` $ git checkout master`
` $ git pull`
` $ git checkout –b translations-1.2.3 --no-track`

Create stubs in the non-English language yml files with the English text for the new strings. The script utilizes the i18n-tasks gem, and the version we've been using to generate is 0.9.4.

` $ ./translation_stubs.sh`

Two zipped language files containing the .yml files will then be generated in the config/locales/ directory. Send these two files to the translation coordinator, who will send to the translators.  It takes typically 3 to 5 days to get them back. When the translated files are received, simply replace all the .yml files with the new ones (do this on the translation branch). Then, merge the branch into master and have PV test on staging (pushing to master will deploy to staging). 

` $ git checkout master`
` $ git merge –-no-ff origin/translations-1.2.3`
` $ git push origin master`

Any translation issues should be fixed on the translations branch and merged into master. 

## Deploy to production

Once code is committed to master, it is an indication that the code is deemed stable and releasable by the team. Typically, once translations are merged into master, the features are complete for the next scheduled release.
Any additional changes must be approved by PV and merged to master before the schedule release time. This allows for the time needed to build and push the docker image to the quay.io repository.

Before deploying, make sure any migrations that are needed have been run. 

Part 1 of the release process involves tagging the master branch in Github. Webapp Releases shows our list of releases. We will generally release using the next minor version.

`$ git checkout master`
`$ git pull`
`$ git tag -a 1.2.3 -m "Preparing for release 1.2.3"`
`$ git push origin master --tags`
 
Note: we are using an annotated tag so that we have additional information about who created the tag. This helps preserve the history.

Part 2 of the release process is to update the production stack on AWS. See the Deployment via Hubot (Floyd) document for these steps.
It is important that the image that gets tagged in quay.io is the image that was built off of the version of master that is tagged on Github during part 1. 
Post Sprint

Create next sprints branches.
Bump the version version.json file to the next release (e.g. "1.2.3" => "1.3.0"). The version should be set according to whether it has new features (minor) or is a bug fix/refactor release (patch). Typically the minor version should be incremented, and the patch version set to 0. See http://semver.org/ for details. 

`$ git checkout -b dev-sprint-<current sprint number> origin/master --no-track`
`...edit version.json`
`$ git add version.json`
`$ git commit -m "bumped version from 1.2.3 to 1.3.0"`
`$ git push -u origin dev-sprint-<current sprint number>`
 
`# Create rc from the new dev branch, which has the updated version number`
`$ git checkout -b rc-sprint-<current sprint number> --no-track`
`$ git push -u origin rc-sprint-<current sprint number>`

## Rolling back a deployment

Use Floyd to deploy the previous version of the webapp.
## Hotfix Workflow

Create a hotfix branch from the currently deployed production tag.  In this example the hotfix branch will be LOP-123.

`$ git checkout 1.2.3 # current  production tag`
`$ git checkout –b LOP-123 -–no-track`


Make changes in the code for the hotfix.

...bump the version in version.js
`$ git add <files to stage for commit>`
`$ git commit –m “LOP-123: fixed the problem”`
`$ git push –u origin LOP-123`

Create a pull request for this branch directly to master. Since this is a hotfix, the 'feature' branch acts as its own RC for this hotfix. So unless there are multiple features being deployed as part of the hotfix, a dedicated RC branch is not needed. 

PV must test the change directly on this feature branch. Upon approval of code review and testing, the pull request can be merged. It is now ready for release. Follow the instructions in the 'Deploy to production' section.

Finally, merge master into required downstream branches (current integration and RC branches).
