# Branching strategy for the team

This document describes our branching strategy. We try to keep our strategy simple and based on the following concepts:

1. `feature` branches are used for all new features
2. `bugfix` branches are used for all bugfixes
3. `feature` and `bugfix` branches are merged into `develop` after code review
4. Only `develop` is merged into `master`
5. We publish the code that is on `master` branch

## Branch naming convention

Use `feature` prefix when creating a new feature branch and `bugfix` prefix when creating a new bugfix branch. Please choose a name that identifies the feature or bug you are working on. Bugs can be identified either by their issue number or by a name that describes the issue. When you are working on a sub-feature, please use the following naming convention: `feature/main-feature/sub-feature` Use lower case letters with dash separator. 

#### Don’t’s
* `myfeature/this-feature-name-got-way-too-long-sorry`
* `feature/feature1`
* `feature/CustomerReviewModule`

#### Do's
* `feature/shopping-module`
* `feature/shopping-module/customer-review`
* `feature/logs-module`
* `feature/logs-module/sync-logs-charts`
* `feature/bug-fix/issue1475`
* `feature/bug-fix/customers-table-not-updating`

## Working on features
We probably won't be able to work on each feature individually due to the size of our organization. Smaller teams will be created and each team can work on a feature.

When a feature is assigned to your team, one of your fellow team members should update his/her local repository by pulling from develop (or from the main-feature branch if you are working on a sub-feature) and then the same person should create a new feature branch. 

The new branch needs to be pushed to Github and then the rest of team can pull the new branch. This ensures that you don't create the same branch multiple times. 

When your team is finished developing a feature and you feel your code is ready to be merged into `develop` then do the following:
1. Push all your changes to Github
2. Let one of the code reviewers know that you are finished
3. After your code is successfully reviewed, it is merged into `develop` by the reviewer

I understand that some of you haven't used Git before or have limited experience with Git. If you feel you didn't completely understand the above or have some questions, the more experienced developers of the team will be happy to help you. We also provide a detailed tutorial after this section. 

// TODO: provide detailed tutorial tomorrow. I'm going to bed now.

To be completed.

Please provide a detailed discussion on how to branch, what branch names to use, and how to commit from Android Studio. Remember, some of us have never used GIT before, it's easier to stick to the Android Studio client at the moment.

// TODO: @GregBaggings to finish and share the video tutorial here. ETA: ~next weekend