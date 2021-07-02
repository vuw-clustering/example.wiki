# About Branches

[Branching in a Nutshell](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell), along with the rest of that chapter of the Pro Git book, is a detailed look at what's going on when you make or merge branches in Git. If you want to understand the underlying structure of what's happening, it's a helpful read, but probably not ideal for complete beginners to Git.

[Github branches help](https://help.github.com/en/articles/about-branches) is a brief and helpful description, but it helps if you already understand the basics of Git.

There are many other tutorials out there on Git branching, but [this Atlassian tutorial](https://www.atlassian.com/git/tutorials/using-branches) appears to be one of the most popular ones, and has lots of helpful diagrams and not too detailed info. The 'interactive tutorial' option at the bottom uses Bitbucket Cloud, which is an alternative to Github that's run by Atlassian, but the main info on the page applies to all forms of Git.

# Master vs. Development Branches and Pull Requests

The core recommendation for the structure of a project repository within the VUW Clustering organisation is that the project should have 2 main branches: `master` and `development`.

Everyone in the group who wants to work on this repository can be given read and write access to the `development` branch, so they can edit that code and commit changes to the **`development` branch only**.

Only the **owner(s)** of that particular project, i.e. the member(s) of the group with ultimate responsibility for that project, should have write access to the `master` branch.

Any time the other members of the group want to update something on the `master` branch, they can submit a "pull request". This tells the project owner that there's a new suggested set of code changes on the development branch. That pull request should then be **reviewed** by the project owner before being merged into the `master` branch.

The reason for this is so that the project owner can look through any suggested changes and check that they're satisfactory, and that they're not going to break anything in the existing project. The other members of the group cannot directly push any code changes into the `master` branch, so they should not be able to break the `master` branch.

If the project owner is happy with the contents of the pull request, they can approve that pull request, meaning that the code will be merged into the `master` branch. 

If the project owner is **not** happy with the contents of the pull request, they can **dismiss** it, meaning that the code will **not** be merged into the `master` branch.

Think of this in terms of a repository for an R package. The `master` branch is the version that's publicly available for other users to download from Github, or the version that's posted to CRAN, and so you want it to always be a fully-working version, so only the project owner can make changes to this branch. 

The `development` branch is the version that the rest of the group has write-access to, so that they can add new features to it, or fix bugs that they've found, but those changes are only on the `development` branch so if they introduced new bugs or problems, they haven't affected the `master` branch.

Note that it will become difficult to merge pull requests from the `development` branch if those pull requests contain a massive set of edits to the code, so it is good to **commit little, and often** to the `development` branch so that each pull request is small and easy to review.

## Feature branches

If anyone wants to start working on a major change to the existing code, they should make a **feature branch** within the `development` branch. Then they, or other members of the group, can continue to make minor changes and bug fixes to the `development` branch before the feature branch is complete.

To set up a feature branch, go to the Github main page for the repository, and click on the "branch: xxxx" button near the top-left and select "development" if that's not already the current branch. Then click on that button again and, in the text box, type in the name of the feature branch you want to create (use an informative name please!), and click on "Create branch: new_feature" to create the branch.

If you're working on the project from your own computer, **make sure to check what branch you're in before committing any code**.

Once the feature is complete, you can merge the `feature` branch into the `development` branch and then delete the `feature` branch.

# How to set up a Protected `master` Branch

Here are the instructions for how to set up the project so that it has `master` and `development` branches, and the `master` branch is a protected branch i.e. only the project owner can make direct changes or accept suggested changes to the `master` branch. Ideally, this should be the **first thing you do after setting up the repository**. You should only need to do it once for each repository, though later in the life of the project you may want to edit which users have access/control for this repository.

**Please follow these instructions carefully, and in order**

1. Navigate to the main Github page for the repository you are setting up (e.g. (https://github.com/vuw-clustering/example)).

2. Set yourself up as the owner of the new repository:
    
    a) Click on "Create new file" and type in CODEOWNERS as the name of the file (all caps). 
    
    b) Insert the following code, but instead of `@lfmcmillan`, put in your own github username prefaced by @. (Note: this means your **username**, **NOT** your email address.) 

    ~~~~
    # This is a comment.
    # Each line is a file pattern followed by one or more owners.
    # These owners will be the default owners for everything in
    # the repo. Unless a later match takes precedence,
    # @lfmcmillan will be requested for review when someone opens a pull request.
    *  @lfmcmillan
    ~~~~

    c) At the bottom of the Create file dialog, add a commit comment e.g. "Create CODEOWNERS file", make sure the option is "Commit directly to the `master` branch" and then click on "Commit new file".
This step makes you the owner of the new repository, which means you will be required to review any pull requests. You can change ownership, or add new owners, at any later stage.

3. Now set yourself up as an administrator of this repository:

    a) Back in the main Github page for the repository, click on "settings" (towards the top right of the page).
    
    b) Then click on "Manage access" in the left-hand menu.
    
    c) Click on the green box that says "Invite teams or people" and type in your Github username in the text box, then click on it. The team that consists of you only should now appear on the list of teams.

    d) Click the dropdown button next to your team and select "admin".

This will give you admin rights for this repository.

4. Now also give the VUW-Clustering administrators admin access to your repository:
    
    a) Back in the main Github page for the repository, click on "settings" (towards the top right of the page).
    
    b) Then click on "Manage access" in the left-hand menu.
    
    c) Click on the green box that says "Invite teams or people" and click on `admin_only` or type in "admin_only" and then click on it. The "admin_only" team should then appear on the list of teams.

    d) Click the dropdown button next to the "admin_only" team and select "admin".

    The reason for giving the VUW-Clustering administrators admin access to your repository is so that they can help more easily if you end up having any problems with your repository.

5. Create the `development` branch:

    a) Click on the "Branch: *master*" button. Type in "development". 

    b) Click on "Create branch: development". 

    This step should create a `development` branch alongside the `master` branch.

6. Make the `master` branch a **protected branch**:

    a) Go to the "settings" page for your repository again (link towards top right on the main repository page).

    b) Click on "branches" in the left-hand menu.

    c) At the top of the "Branch protection rules" section, click on "Add rule".

    d) In the "New rule" page, type in `master` into the box at the top labelled "Branch name pattern". (Note: the reason it's called "Branch name *pattern*" is because you can set up rules to apply to a subset of branches that follow a particular pattern, e.g. all of the branches under `development`, but for now we're going to ignore that functionality.)

    e) Now click on the box next to "Require pull request reviews before merging". This will cause more sub-options to appear below this option.

    f) Leave the "Required approving reviews" set to 1 for now.

    g) Click on "Require review from Code Owners". These are the owners of the project specified in the "CODEOWNERS" file you created at Step 2. This means that the owner of the project will have to review any suggested changes before they get merged into the `master` branch.
 
    h) Optionally, but recommended, also click on "Restrict who can dismiss pull request reviews". This will automatically set the repository so that only the VUW-clustering administrators, and anyone else with admin rights to this repository, can dismiss pull request reviews (i.e. reject those pull requests).

    i) Non-optionally, scroll down to near the bottom, and click on "Restrict who can push to matching branches". This will automatically set the repository so that only the VUW-clustering administrators, and anyone else with *admin* rights to this repository, can push directly to the `master` branch without going through the pull request process. 

Provided you've already set yourself and the VUW-clustering admins up as repository administrators in Steps 3 and 4, either team should be able to push directly to the `master` branch, and everyone else will have to commit to the `development` branch and then submit pull requests to ask for their code changes to be merged into the `master` branch.

# Other resources

Github has several pages relating to protected branches, code owners, pull requests, and pull request reviews. This is a limited selection:

https://help.github.com/en/articles/repository-permission-levels-for-an-organization

https://help.github.com/en/articles/about-code-owners

https://help.github.com/en/articles/about-protected-branches

https://help.github.com/en/articles/about-required-reviews-for-pull-requests

https://help.github.com/en/articles/about-pull-request-reviews

https://help.github.com/en/articles/reviewing-proposed-changes-in-a-pull-request