This page has a few tips about running Git via RStudio.

In order to use Git from within RStudio, you have to use RStudio Projects, because each repository in Git is connected to an RStudio Project, so that RStudio knows to look just within that Project for changes to the repository etc.

There are two ways to connect RStudio to a Github repository. Either you set up a local Git repository for an existing RStudio project, then move it over to Github, or you set up a repository on Github and then create an RProject locally from that Github repository.

The HappyGitWithR page has instructions for both: [Happy Git with R -- New Repo, Github First](https://happygitwithr.com/new-github-first.html) and [Happy Git with R -- Existing Repo, Github Last](https://happygitwithr.com/existing-github-last.html)

## RProj file

Whichever way you choose, you should **not** check the .RProj file into Git. That is because the .RProj file is used locally to tell RStudio what options should be applied to the project within RStudio. But if you set up the repository as an RStudio project on multiple different computers, or if different people set up RStudio projects on their own computers, then you may end up with each person committing their own version of .RProj each time. So you should add the .RProj file to the **.gitignore** file and then commit that .gitignore file.

## .gitignore

The .gitignore file contains all the names of files and folders that are ignored by Git, so that it won't notice or care when you make changes to those files. If you want to put a folder in .gitignore and ignore all files below it, just add the folder name in the format "foldername/" as a new line in the .gitignore file.

If you have large simulated or real datasets, these should almost always be added to .gitignore, because otherwise the git repository will very quickly become very large.

## Nested repositories are BAD

You may have a large working folder, with various .tex files, code files, .Rmd files, etc. and within that you may have an R package, but it is not a good idea to create nested repositories e.g. one for the R package and one outside that that contains the R package repository and all the text files. In that circumstance, you'd be better off creating the R package repository in a folder beside the working folder instead of within it, so that Git doesn't get confused by finding a Git repository within a Git repository.

You can always open files from both projects in a single instance of RStudio, or you can open multiple instances of RStudio (in Windows, open RStudio once, then right-click on the icon again and click on the "Rstudio" button to open a new RStudio window alongside the first one). 

