These are some instructions and tips for how to get set up to use the group's GitHub repositories.

# Setup Options

Once you understand the basic principles of Git, it is possible to simply use Git by dragging and dropping your latest code files into the upload page on Github and committing them via the website, without using any kind of Git client or the shell, so if you want to stick with that, that's fine, and you won't need to read the rest of this page.

Otherwise, you're going to need to install Git on any computer that you're using to commit your code to Github (i.e. mainly your work computer). If your work machine is an ECS machine at VUW it should already have Git installed, otherwise you will have to install it.

Once you have Git installed, you can either use it directly from the terminal or you can use it within a Git client (e.g. ECS computers have Git Kraken installed) or from within Rstudio.

# Git Shell

Even if you are using Git using a Git client or Rstudio, you will probably occasionally need to use the Git shell to write typed commands, esp. if you're trying to do something slightly complicated. For Linux users, this is just the terminal, so you should be fine with that already. For everyone else, this page on HappyGitWithR may be useful:

[Happy Git with R -- Shell](https://happygitwithr.com/shell.html)

One additional option not listed on that site: if you're using Git Kraken because it's already installed on the ECS machines, then you can get to the Shell by going to File menu --> Open Terminal

That site generally has a lot of helpful tips for setting up Git, so if you just want to follow the instructions on there you can skip the rest of this guide.

# SSH Keys

If you want to connect your computer to the Github server so that you can commit code directly from your machine, then in the long run it's going to be more efficient to set up an SSH key for that machine. The SSH key tells Github that your machine is a trusted source, so that Github will accept commits from that source. 

1. You need to generate a pair of SSH keys on your machine. [This page](https://happygitwithr.com/ssh-keys.html) has instructions for how to generate the SSH key pair, which you can do from the terminal or command line, or directly from within Rstudio if you're going to be committing to Github from Rstudio. 

2. Once you have a pair of SSH keys, you need to copy the *public* key to the clipboard. 

3. Then you need to go to Github, and click in the top right corner to see links relating to your account on Github, and click on "Settings". Then from the left-hand menu, click on "SSH and GPG keys".

4. Once you're on the "SSH and GPG keys" page within your personal account settings, click on "New SSH key" and paste the public key from the clipboard into the large box. It will probably include an auto-generated "Title" for that key,  but feel free to type in your own choice of label for that key, bearing in mind that you need to be able to tell what computer it relates to. Then click "Add SSH key" and Github should load in that key, and take you back to the SSH & GPG keys page showing a list of your SSH keys, now with the entry you just created. 
Hooray! You now have a link from Github to this computer, and you should be able to commit to Github directly from this computer.

5. The very first time you try to commit code to Github from that computer via SSH, you will probably get a message that looks something like this:

    ~~~~
    The authenticity of host 'github.com (IP ADDRESS)' can't be established.
    RSA key fingerprint is 16:27:ac:a5:76:28:2d:36:63:1b:56:4d:eb:df:a6:48.
    Are you sure you want to continue connecting (yes/no)?
    ~~~~

    That's just because the SSH key is new, so type "yes", and press Enter, and then the SSH key will be accepted and you shouldn't see that message again.

6. Repeat this process for any other computer from which you want to commit directly to Github. You don't have to sort out all your computers at once, you can wait until the first time you want to commit from a particular computer.

# Troubleshooting

If you think you have SSH set up, but you're using Git from Rstudio and whenever you try to connect to a Github repository it still keeps asking you for your Github username and password, then the problem may be that you are connecting via HTTPS instead of HTTP. This can happen if you set up your repository on Github initially, then used Rstudio --> New Project --> Version Control to set up the local copy of the repository based on the Github repository, as Rstudio may automatically use the HTTPS version of the Github repository URL.

If you want to use SSH, you shouldn't use HTTPS as well as SSH, so you need to switch to just using HTTP. Check whether you're using HTTPS by going to Rstudio --> Tools --> Project Options --> Git/SVN. If the path starts with "https" then you're using HTTPS.

Reset to using HTTP by opening a shell/terminal and typing something like:

git config remote.origin.url git@github.com:your_username/your_project.git

inserting your Github username and your project name as required. You can go back to Project Options to see if the origin has changed. If it now starts with "git@github" then you're now using HTTP, and the SSH key should start to work so you shouldn't be asked for your username and password for Github *for this project*.

If you then get asked for your Github username and password for other projects, you will need to reset each one of them to HTTP as well, sorry.