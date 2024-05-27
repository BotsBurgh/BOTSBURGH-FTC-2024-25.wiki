Reviewing other people's code is important for three reasons:

1. You get to weigh in on the design of the code, before it is officially added to the robot.
2. You may catch a bug or mistake that would have gone by unnoticed.
3. You familiarize yourself with the relevant portion of the codebase, and may even learn a thing or two!

All pull requests must be approved by at least one other person before they can be merged. You may occasionally receive a request to review a PR, but that is more of a suggestion than a requirement. In reality, you are encouraged to review PRs that you find interesting, even ones that have already been reviewed! The more eyes the better.

This guide hopes to document how to review a pull request, as well as some tips and best practices.

## Viewing changed files

You can view all of the changes in a pull request by clicking the "Files changed" button.

<img width="636" src="https://github.com/BotsBurgh/BOTSBURGH-FTC-2024-25/assets/59022059/4a1f0d3d-1479-483c-8b71-c58059db28cf">

This will show you a list of all files changed, in a format known as a diff (or difference). The green right side is text added, while the red left side is text removed.

<img width="1081" src="https://github.com/BotsBurgh/BOTSBURGH-FTC-2024-25/assets/59022059/8deb5f5f-1090-4936-b740-2f96fc580c6e">

In the above example, the text `4.2` on line 3 was removed and replaced with `6.4`. Additionally, the date the file was last modified was added on line 1.

If one of the changes doesn't look right, hover over it and click the blue plus to add a comment.

<img width="540" src="https://github.com/BotsBurgh/BOTSBURGH-FTC-2024-25/assets/59022059/c4bcab7c-7f49-48f2-b288-ed688a889558">

You can select "Add single comment," which will publish the comment immediately, or "Start a review," will let you publish all of your comments together in a single batch. I recommend selecting "Start a review" for most scenarios, unless you have a once-off comment.

When you have finished looking over a file, click the "Viewed" checkbox to minimize it. This is one of the best ways to keep track of your progress as you review a pull request. If the author makes additional changes after you review the pull request, any affected files will be automatically un-minimized.

<img width="1081" src="https://github.com/BotsBurgh/BOTSBURGH-FTC-2024-25/assets/59022059/6e170c83-009f-48ea-9069-7d5ac287ca1b">

When you have finished reviewing all changes, scroll back to the top of the page and select "Review changes." Here you may select whether you approve the changes, request changes, or just comment on the pull request.

1. Approve - You agree with the changes and are content with them being merged as they currently are.
2. Request changes - There is something that needs fixed. Selecting this will prevent the pull request from being merged until it is resolved.
3. Comment - You just looked over the code, though are not giving an explicit approval.

<img width="658" src="https://github.com/BotsBurgh/BOTSBURGH-FTC-2024-25/assets/59022059/c40c14ca-c2cf-449b-9332-fdc4bdaed41b">

Once you are done, select "Submit review" to publish it. Thank you!

## Testing changes locally

Some changes are more complex and will require testing before they can be merged. These pull requests will have the `S-Needs-Testing` label. [Click here](https://github.com/BotsBurgh/BOTSBURGH-FTC-2024-25/pulls?q=is%3Apr+is%3Aopen+label%3AS-Needs-Testing) to view just these PRs!

Once you have found a PR, there are a few ways to test it. When in doubt, go down the list:

1. Checkout the changes in Android Studio
2. Sync and build the project
3. Load the code on the robot

### Checkout the changes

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

### Building the project

Now that you have the code, you need to build it locally. Click the icon highlighted below to run a Gradle Sync, which updates any configuration and downloads new dependencies.

<img width="1552" src="https://github.com/BotsBurgh/BOTSBURGH-FTC-2024-25/assets/59022059/65898474-f929-45de-b700-21780eef0182">

Once that finishes, select the "TeamCode" configuration and click the build button to build the project.

<img width="1552" alt="Untitled" src="https://github.com/BotsBurgh/BOTSBURGH-FTC-2024-25/assets/59022059/a499a1a7-31cb-4593-8f0e-0d2b1a3866cc">

If the build passed, it will say `BUILD SUCCESSFUL` in the output. If it does not, then consider reading through the error message and commenting about it when you review the pull request.

### Running the code on the robot

**TODO**

## Requesting changes

## Approving
