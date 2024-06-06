Some changes are more complex and will require testing before they can be merged. These pull requests will have the `S-Needs-Testing` label. [Click here](https://github.com/BotsBurgh/BOTSBURGH-FTC-2024-25/pulls?q=is%3Apr+is%3Aopen+label%3AS-Needs-Testing) to view just these PRs!

Once you have found a PR, there are a few ways to test it. When in doubt, go down the list:

1. Checkout the changes in Android Studio
2. Sync and build the project
3. Load the code on the robot

## Checkout the changes

The first step in testing is to checkout the changes locally on your computer. The easiest method is by copying the name of the branch and running `git checkout`.

First, open up the pull request and copy the branch name to your clipboard using the highlighted button below.

<img width="802" src="https://github.com/BotsBurgh/BOTSBURGH-FTC-2024-25/assets/59022059/91fb4bd1-5c09-489f-a36d-3738982a9a03">

Next, open up Android Studio and create a new terminal.

<img width="507" src="https://github.com/BotsBurgh/BOTSBURGH-FTC-2024-25/assets/59022059/e3eca12b-2376-41a0-8840-172749067c44">

Before you can download the changes locally, you need to ensure you have a clean workspace. Run the following commands in the terminal:

```shell
# This puts all of your current changes into the stash.
# If you want to recover them in the future, run `git stash pop`!
git stash push

# Next, we switch to the main branch.
git switch main

# Now we download all of the latest changes for the main branch.
# This does not download the changes from the pull request, but is instead a good habit so you have up-to-date code.
git pull
```

Now, all of your current changes should be safely stashed away and you are up-to-date with the Github repository. You can now finally checkout the pull request.

```shell
# Replace `BRANCH_NAME` with the name you copied earlier!
git checkout BRANCH_NAME
```

Congrats! You should now have all of the changes as described by the pull request.

## Building the project

Now that you have the code, you need to build it locally. Click the icon highlighted below to run a Gradle Sync, which updates any configuration and downloads new dependencies.

<img width="1552" src="https://github.com/BotsBurgh/BOTSBURGH-FTC-2024-25/assets/59022059/65898474-f929-45de-b700-21780eef0182">

Once that finishes, select the "TeamCode" configuration and click the build button to build the project.

<img width="1552" alt="Untitled" src="https://github.com/BotsBurgh/BOTSBURGH-FTC-2024-25/assets/59022059/a499a1a7-31cb-4593-8f0e-0d2b1a3866cc">

If the build passed, it will say `BUILD SUCCESSFUL` in the output. If it does not, then consider reading through the error message and commenting about it when you review the pull request.

## Running unit tests

First, open up the Gradle tab on the right side of Android studio and click the "Execute Gradle Task" button.

<img width="1552" src="https://github.com/BotsBurgh/BOTSBURGH-FTC-2024-25/assets/59022059/5ea3d4a2-d054-476d-96ff-b91cc8ea2a75">

Next, type in `testDebugUnitTest` into the text box and hit enter.

<img width="716" src="https://github.com/BotsBurgh/BOTSBURGH-FTC-2024-25/assets/59022059/f1a4b1c2-c1e5-4ff5-bed2-e9e372a59c57">

The tests should now be run. If you need to do this again, you can select the newly-created configuration on the top of the screen and click the run button. (Make sure you switch back to "TeamCode" when you push code to the robot!)

<img width="1552" src="https://github.com/BotsBurgh/BOTSBURGH-FTC-2024-25/assets/59022059/3a55dfde-8162-455a-b8cf-07c7161aca03">

## Running the code on the robot

**TODO**