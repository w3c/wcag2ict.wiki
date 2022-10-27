## Notifications

GitHub can inundate your inbox with email if your notifications are set to watch all activity (the default). Be sure to modify them to a level that's comfortable for you. There are two ways to handle GitHub notifications:
* **Set up an email rule**: Notifications come from notifications@github.com, so set up an email rule to put them into a particular folder
* **Adjust your watch level**: By default, when you join in on a repository you have the maximum notifications - ALL of them. To adjust the notifications for the wcag2ict repository, do the following:
1. Go to the [wcag2ict repository](https://github.com/w3c/wcag2ict).
1. Open the _Unwatch_ drop-down on the top right 
1. Change to your desired setting. Suggest you use either **_Participating and @mentions_** or **_Ignore_**.

There are other ways to set up notifications more globally. If you want to check those out, go to the GitHub resource [Configuring notifications](https://docs.github.com/en/account-and-profile/managing-subscriptions-and-notifications-on-github/setting-up-notifications/configuring-notifications).

## Issues

Issues are how we receive comments on the draft Note and how chunks of work will be broken up and tracked for progress. Issues go into our agile pipeline for the GitHub [WCAG2ICT Note Update project](https://github.com/orgs/w3c/projects/13) where they can be prioritized and taken up by task force participants to weigh in on and complete.

Actions you can take regarding issues:
- Open a new issue
- Tagging
- Assigning someone
- Filtering
- Commenting
- Adding milestones
- Mentioning others using @mention (e.g. @maryjom)
- Referencing other issues using #_Issue number_
- Referencing pull requests with changes made due to handling the issue

[GitHub help topics for issues](https://docs.github.com/en/issues/tracking-your-work-with-issues)

### Markdown

GitHub uses Markdown for composing and replying to issues.  [Markdown basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) is surprisingly easy to pick up.

## Making changes in your own branch

I've created a couple of videos for you to test out making some changes.

1. [Using the GitHub Web UI to propose changes](https://ibm.webex.com/ibm/ldr.php?RCID=e2a110acdf3066cda9fa8fa416d856c2) with the password: XtfRfKW5
1. [Using GitHub desktop and a desktop code editor to propose changes](https://ibm.webex.com/ibm/ldr.php?RCID=c5bd39a277f76781c091cb10acc2d255) with the password: pXDwP4Da

## Creating a branch
A branch is a copy of the code repository for you to work with. All users can do the following to create their working branch directly from the web interface.

1. Go to the [WCAG2ICT GitHub repository](https://github.com/w3c/wcag2ict)
1. Click on _Main_ dropdown and you should see an entry field that's labeled _find or create a branch..._
1. In that entry field, type in a new branch that's yours. Start with your initials, then add -test-branch (e.g. mjm-test-branch) and then activate the **_create branch: your-test-branch from main_** to create it. In the future, you'll name the branch specific to what you are working on - either an issue number and/or a 2-3 word description like **add-1-1-1**. You cannot use unusual characters or spaces in the branch name.
1. Check that **_main_** changed to **_your-branch-name_**

## Making changes to the file

Right now the entire WCAG2ICT document is in a single file called index.html. If you want to make changes:
1. Activate the _Go to file_ button
1. Click on index.html in the list of files
1. Use the pencil (edit) icon dropdown select _**Edit this file**_
1. Change the line wrap mode from _**No wrap**_ to _**Soft wrap**_ so you don't have to scroll in 2 directions.
1. Make your edits.
1. Scroll to the bottom and in the entry field, add a few words to describe the change. Note, this field will either be labeled "Commit changes" if you had manually created your own branch or "Propose changes" if you are letting GitHub automatically create a branch.
1. If you aren't already working from your own branch, GitHub will let you automatically create a new one off of main and will create a pull request for you. 
1. Use the _**Propose changes**_ button to save your work.

NOTE: If you had manually created your own branch, instead of seeing a _**Propose changes**_ button, you'll see a _**Commit changes**_ button. Additionally, a pull request won't automatically be created, so you'll have to manually do that.

## Creating a Pull Request
1. 
