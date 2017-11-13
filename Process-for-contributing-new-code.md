Here's an overview of the process we follow to contribute new code to the [sidewalk repo](https://github.com/ProjectSidewalk/SidewalkWebpage). 

## `develop` Branch for Resolving Issues
The production server, [projectsidewalk.io](projectsidewalk.io), runs the main `master` branch of the git repo which contains stable code. For adding new features, fixing issues and bugs, we have another branch called `develop`. When you start to work on an issue, you need to create a branch for your work from the `develop` branch (since it has the latest code). 

## Issue Branch Naming Conventions
To name your branch, follow this convention:

`<git-issue-no>-<main category>-issue-description`

E.g. You are implementing a fix for this issue: https://github.com/ProjectSidewalk/SidewalkWebpage/issues/474

So the name of the branch would be: `474-admin-update-activities-table`

Here, 'admin' is the main category. More examples could be 'landing-page', 'faq', 'onboarding' etc. For some issues, there might not be a category. In those cases, just omit that part from the branch name. 

This nomenclature helps to automatically add a label 'work-in-progress' to the issue you are working on when you publish the branch to the repo and provides a good descriptive branch name.

## Submitting PRs
Finally, when you [submit a pull-request](https://help.github.com/articles/creating-a-pull-request/) that will be reviewed before we merge it with `develop` branch (and consequently to `master` branch), write descriptive titles and most importantly, in the pull request description, mention the following things:
1. "Resolves/Fixes `<#issue-number>`": Write either the words "Resolves" or "Fixes" along with the issue/bug number. It needs to be added when you **create the PR**. This will automatically add the "pull-request-submitted" label to the issue you are working on and to the pull request. For an example, [see this PR](https://github.com/ProjectSidewalk/SidewalkWebpage/pull/458). Mention this phrase also in the PR title e.g. "Resolves #345: <PR title>" 
2. Add a brief description of the main changes you made and if it would have any side-effects to other parts of the application. Again, refer to the previous example for reference.

The automatic labeling ('work-in-progress' or 'pull-request-submitted') is done by [waffebot](https://waffle.io/) that we use for managing issues. Hence, the requirements. Ask before closing an issue associated with a pull-request. The protocol is to test the fix on both the issue branch and `develop` before closing the issue.

**Things to keep in mind:**
1. Keep the PR small - only related to the issue in hand. Don't try to solve too many issues in one PR.
2. Before submitting PRs for UI related issues, provide a before and after screenshot in the _issue thread_ first. The team will provide their comments and we will come to a conclusion there. Then submit the PR. The PR thread should be reserved for all comments related to the implementation and things that come during testing.